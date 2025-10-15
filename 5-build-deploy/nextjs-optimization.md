# Next.js Optimization Guide

Next.js provides powerful built-in optimizations for React applications. This guide covers SSR, SSG, image optimization, and performance techniques specific to Next.js.

## 🚀 Getting Started

### Next.js Features Overview
- **Server-Side Rendering (SSR)**: Render pages on the server
- **Static Site Generation (SSG)**: Pre-render pages at build time
- **Image Optimization**: Automatic image optimization and lazy loading
- **Font Optimization**: Automatic font optimization and preloading
- **Bundle Analysis**: Built-in bundle analyzer
- **API Routes**: Serverless API endpoints

### Installation and Setup
```bash
# Create Next.js app
npx create-next-app@latest my-app --typescript --tailwind --eslint

# Install additional optimization packages
npm install next-themes next-seo next-sitemap
npm install --save-dev @next/bundle-analyzer
```

## ⚙️ Build Configuration

### Next.js Config Optimization
```javascript
// next.config.js
const withBundleAnalyzer = require('@next/bundle-analyzer')({
  enabled: process.env.ANALYZE === 'true',
});

module.exports = withBundleAnalyzer({
  // Performance optimizations
  swcMinify: true,                    // Use SWC minifier (faster than Terser)
  compress: true,                     // Enable gzip compression
  
  // Image optimization
  images: {
    domains: ['example.com', 'cdn.example.com'],
    formats: ['image/webp', 'image/avif'],
    deviceSizes: [640, 750, 828, 1080, 1200, 1920, 2048, 3840],
    imageSizes: [16, 32, 48, 64, 96, 128, 256, 384],
    minimumCacheTTL: 60,
  },
  
  // Font optimization
  optimizeFonts: true,
  
  // Experimental features
  experimental: {
    optimizeCss: true,                // Enable CSS optimization
    optimizePackageImports: ['@mui/material', 'lodash'],
    turbo: {
      rules: {
        '*.svg': {
          loaders: ['@svgr/webpack'],
          as: '*.js',
        },
      },
    },
  },
  
  // Webpack customization
  webpack: (config, { buildId, dev, isServer, defaultLoaders, webpack }) => {
    // Optimize bundle splitting
    if (!dev && !isServer) {
      config.optimization.splitChunks.cacheGroups = {
        ...config.optimization.splitChunks.cacheGroups,
        vendor: {
          test: /[\\/]node_modules[\\/]/,
          name: 'vendors',
          chunks: 'all',
          priority: 10,
        },
        common: {
          name: 'common',
          minChunks: 2,
          chunks: 'all',
          priority: 5,
          reuseExistingChunk: true,
        },
      };
    }
    
    return config;
  },
  
  // Headers for caching and security
  async headers() {
    return [
      {
        source: '/:path*',
        headers: [
          {
            key: 'X-DNS-Prefetch-Control',
            value: 'on'
          },
          {
            key: 'X-XSS-Protection',
            value: '1; mode=block'
          },
          {
            key: 'X-Frame-Options',
            value: 'SAMEORIGIN'
          },
          {
            key: 'X-Content-Type-Options',
            value: 'nosniff'
          },
        ],
      },
      {
        source: '/static/:path*',
        headers: [
          {
            key: 'Cache-Control',
            value: 'public, max-age=31536000, immutable',
          },
        ],
      },
    ];
  },
  
  // Redirects and rewrites
  async redirects() {
    return [
      {
        source: '/old-page',
        destination: '/new-page',
        permanent: true,
      },
    ];
  },
  
  async rewrites() {
    return [
      {
        source: '/api/:path*',
        destination: 'https://api.example.com/:path*',
      },
    ];
  },
});
```

## 🎯 Rendering Strategies

### Static Site Generation (SSG)
```javascript
// pages/blog/[slug].js
import { GetStaticProps, GetStaticPaths } from 'next';
import Head from 'next/head';

export default function BlogPost({ post }) {
  return (
    <>
      <Head>
        <title>{post.title}</title>
        <meta name="description" content={post.excerpt} />
        <meta property="og:title" content={post.title} />
        <meta property="og:description" content={post.excerpt} />
        <meta property="og:image" content={post.image} />
      </Head>
      
      <article>
        <h1>{post.title}</h1>
        <div dangerouslySetInnerHTML={{ __html: post.content }} />
      </article>
    </>
  );
}

export const getStaticPaths: GetStaticPaths = async () => {
  const posts = await fetch('https://api.example.com/posts');
  const data = await posts.json();
  
  const paths = data.map((post) => ({
    params: { slug: post.slug },
  }));
  
  return {
    paths,
    fallback: 'blocking', // or true for ISR
  };
};

export const getStaticProps: GetStaticProps = async ({ params }) => {
  const post = await fetch(`https://api.example.com/posts/${params.slug}`);
  const data = await post.json();
  
  if (!data) {
    return {
      notFound: true,
    };
  }
  
  return {
    props: { post: data },
    revalidate: 3600, // ISR: revalidate every hour
  };
};
```

### Server-Side Rendering (SSR)
```javascript
// pages/dashboard.js
import { GetServerSideProps } from 'next';
import { getSession } from 'next-auth/react';

export default function Dashboard({ user, data }) {
  return (
    <div>
      <h1>Welcome, {user.name}!</h1>
      <div>
        {/* Render server-side data */}
        {data.map(item => (
          <div key={item.id}>{item.title}</div>
        ))}
      </div>
    </div>
  );
}

export const getServerSideProps: GetServerSideProps = async (context) => {
  const session = await getSession(context);
  
  if (!session) {
    return {
      redirect: {
        destination: '/auth/login',
        permanent: false,
      },
    };
  }
  
  const data = await fetch('https://api.example.com/user-data', {
    headers: {
      Authorization: `Bearer ${session.accessToken}`,
    },
  });
  
  return {
    props: {
      user: session.user,
      data: await data.json(),
    },
  };
};
```

### Incremental Static Regeneration (ISR)
```javascript
// pages/products/[id].js
export const getStaticProps: GetStaticProps = async ({ params }) => {
  const product = await fetch(`https://api.example.com/products/${params.id}`);
  const data = await product.json();
  
  return {
    props: { product: data },
    revalidate: 60, // Revalidate every 60 seconds
  };
};

export const getStaticPaths: GetStaticPaths = async () => {
  // Pre-generate popular products
  const popularProducts = await fetch('https://api.example.com/products/popular');
  const data = await popularProducts.json();
  
  const paths = data.map((product) => ({
    params: { id: product.id },
  }));
  
  return {
    paths,
    fallback: 'blocking', // Generate other products on-demand
  };
};
```

## 🖼️ Image Optimization

### Next.js Image Component
```javascript
// components/OptimizedImage.js
import Image from 'next/image';

export default function OptimizedImage({ src, alt, width, height, priority = false }) {
  return (
    <Image
      src={src}
      alt={alt}
      width={width}
      height={height}
      priority={priority}
      placeholder="blur"
      blurDataURL="data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQ..."
      sizes="(max-width: 768px) 100vw, (max-width: 1200px) 50vw, 33vw"
      quality={85}
      loading={priority ? 'eager' : 'lazy'}
    />
  );
}

// Usage
function HeroSection() {
  return (
    <section>
      <OptimizedImage
        src="/hero-image.jpg"
        alt="Hero image"
        width={1920}
        height={1080}
        priority={true}
      />
    </section>
  );
}
```

### Responsive Images
```javascript
// components/ResponsiveImage.js
import Image from 'next/image';

export default function ResponsiveImage({ src, alt, className = '' }) {
  return (
    <div className={`relative ${className}`}>
      <Image
        src={src}
        alt={alt}
        fill
        style={{ objectFit: 'cover' }}
        sizes="(max-width: 768px) 100vw, (max-width: 1200px) 50vw, 33vw"
        priority={false}
        loading="lazy"
      />
    </div>
  );
}
```

### Image Gallery with Optimization
```javascript
// components/ImageGallery.js
import { useState } from 'react';
import Image from 'next/image';

export default function ImageGallery({ images }) {
  const [selectedImage, setSelectedImage] = useState(0);
  
  return (
    <div className="image-gallery">
      <div className="main-image">
        <Image
          src={images[selectedImage].src}
          alt={images[selectedImage].alt}
          width={800}
          height={600}
          priority={selectedImage === 0}
          sizes="(max-width: 768px) 100vw, 800px"
        />
      </div>
      
      <div className="thumbnail-grid">
        {images.map((image, index) => (
          <button
            key={index}
            onClick={() => setSelectedImage(index)}
            className={`thumbnail ${index === selectedImage ? 'active' : ''}`}
          >
            <Image
              src={image.thumbnail}
              alt={image.alt}
              width={100}
              height={100}
              sizes="100px"
            />
          </button>
        ))}
      </div>
    </div>
  );
}
```

## 🔧 Performance Optimizations

### Dynamic Imports
```javascript
// components/LazyComponent.js
import dynamic from 'next/dynamic';

// Lazy load heavy components
const HeavyChart = dynamic(() => import('./HeavyChart'), {
  loading: () => <div>Loading chart...</div>,
  ssr: false, // Don't render on server
});

const MapComponent = dynamic(() => import('./MapComponent'), {
  loading: () => <div>Loading map...</div>,
  ssr: false,
});

export default function Dashboard() {
  const [showChart, setShowChart] = useState(false);
  
  return (
    <div>
      <button onClick={() => setShowChart(!showChart)}>
        Toggle Chart
      </button>
      
      {showChart && <HeavyChart />}
      <MapComponent />
    </div>
  );
}
```

### Code Splitting by Route
```javascript
// pages/_app.js
import { useRouter } from 'next/router';
import { useEffect } from 'react';

function MyApp({ Component, pageProps }) {
  const router = useRouter();
  
  useEffect(() => {
    // Preload next page on hover
    const handleMouseEnter = (e) => {
      const href = e.target.getAttribute('href');
      if (href && href.startsWith('/')) {
        router.prefetch(href);
      }
    };
    
    document.addEventListener('mouseenter', handleMouseEnter, true);
    return () => document.removeEventListener('mouseenter', handleMouseEnter, true);
  }, [router]);
  
  return <Component {...pageProps} />;
}

export default MyApp;
```

### Bundle Analysis
```javascript
// scripts/analyze-bundle.js
const { BundleAnalyzerPlugin } = require('webpack-bundle-analyzer');

module.exports = {
  webpack: (config, { isServer }) => {
    if (process.env.ANALYZE === 'true') {
      config.plugins.push(
        new BundleAnalyzerPlugin({
          analyzerMode: 'static',
          openAnalyzer: false,
          reportFilename: isServer ? '../analyze/server.html' : './analyze/client.html',
        })
      );
    }
    return config;
  },
};
```

## 📊 SEO and Performance

### SEO Optimization
```javascript
// components/SEO.js
import Head from 'next/head';

export default function SEO({ title, description, image, url }) {
  return (
    <Head>
      <title>{title}</title>
      <meta name="description" content={description} />
      <meta property="og:title" content={title} />
      <meta property="og:description" content={description} />
      <meta property="og:image" content={image} />
      <meta property="og:url" content={url} />
      <meta property="og:type" content="website" />
      <meta name="twitter:card" content="summary_large_image" />
      <meta name="twitter:title" content={title} />
      <meta name="twitter:description" content={description} />
      <meta name="twitter:image" content={image} />
      <link rel="canonical" href={url} />
    </Head>
  );
}

// Usage
export default function BlogPost({ post }) {
  return (
    <>
      <SEO
        title={post.title}
        description={post.excerpt}
        image={post.image}
        url={`https://example.com/blog/${post.slug}`}
      />
      <article>
        <h1>{post.title}</h1>
        <div dangerouslySetInnerHTML={{ __html: post.content }} />
      </article>
    </>
  );
}
```

### Performance Monitoring
```javascript
// pages/_app.js
import { useEffect } from 'react';
import { useRouter } from 'next/router';

export default function MyApp({ Component, pageProps }) {
  const router = useRouter();
  
  useEffect(() => {
    // Track page views
    const handleRouteChange = (url) => {
      if (window.gtag) {
        gtag('config', process.env.NEXT_PUBLIC_GA_ID, {
          page_path: url,
        });
      }
    };
    
    router.events.on('routeChangeComplete', handleRouteChange);
    return () => router.events.off('routeChangeComplete', handleRouteChange);
  }, [router.events]);
  
  useEffect(() => {
    // Track Core Web Vitals
    if (typeof window !== 'undefined' && 'web-vitals' in window) {
      import('web-vitals').then(({ getCLS, getFID, getFCP, getLCP, getTTFB }) => {
        getCLS(console.log);
        getFID(console.log);
        getFCP(console.log);
        getLCP(console.log);
        getTTFB(console.log);
      });
    }
  }, []);
  
  return <Component {...pageProps} />;
}
```

## 🚨 Common Issues & Solutions

### 1. Image Optimization Issues
```javascript
// ❌ Problem: Images not optimizing
<Image src="/image.jpg" alt="Image" width={500} height={300} />

// ✅ Solution: Proper configuration
// next.config.js
module.exports = {
  images: {
    domains: ['example.com'],
    formats: ['image/webp', 'image/avif'],
  },
};
```

### 2. Bundle Size Issues
```javascript
// ❌ Problem: Large bundle sizes
import { Button, TextField, Dialog } from '@mui/material';

// ✅ Solution: Tree shaking and dynamic imports
import Button from '@mui/material/Button';
import TextField from '@mui/material/TextField';
const Dialog = dynamic(() => import('@mui/material/Dialog'), { ssr: false });
```

### 3. SSR Hydration Issues
```javascript
// ❌ Problem: Hydration mismatch
function Component() {
  const [mounted, setMounted] = useState(false);
  
  useEffect(() => {
    setMounted(true);
  }, []);
  
  if (!mounted) return null;
  
  return <div>{new Date().toLocaleString()}</div>;
}

// ✅ Solution: Use dynamic imports with ssr: false
const Component = dynamic(() => import('./Component'), { ssr: false });
```

## 📚 Additional Resources

- [Next.js Documentation](https://nextjs.org/docs)
- [Next.js Performance Guide](https://nextjs.org/docs/advanced-features/measuring-performance)
- [Next.js Image Optimization](https://nextjs.org/docs/basic-features/image-optimization)
- [Next.js Bundle Analyzer](https://www.npmjs.com/package/@next/bundle-analyzer)
- [Next.js SEO Guide](https://nextjs.org/learn/seo/introduction-to-seo)
