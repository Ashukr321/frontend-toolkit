# GraphQL Optimization Guide

GraphQL provides powerful query capabilities but requires careful optimization for performance. This guide covers query optimization, caching strategies, and best practices for GraphQL in frontend applications.

## 🚀 Getting Started

### GraphQL Client Setup
```bash
# Apollo Client
npm install @apollo/client graphql

# Relay
npm install react-relay relay-runtime

# urql
npm install urql graphql

# GraphQL Code Generator
npm install --save-dev @graphql-codegen/cli @graphql-codegen/typescript
```

### Basic Apollo Setup
```javascript
// apollo-client.js
import { ApolloClient, InMemoryCache, createHttpLink } from '@apollo/client';
import { setContext } from '@apollo/client/link/context';

const httpLink = createHttpLink({
  uri: '/graphql',
});

const authLink = setContext((_, { headers }) => {
  const token = localStorage.getItem('token');
  return {
    headers: {
      ...headers,
      authorization: token ? `Bearer ${token}` : '',
    },
  };
});

export const apolloClient = new ApolloClient({
  link: authLink.concat(httpLink),
  cache: new InMemoryCache({
    typePolicies: {
      Query: {
        fields: {
          users: {
            merge(existing, incoming) {
              return incoming;
            },
          },
        },
      },
    },
  }),
  defaultOptions: {
    watchQuery: {
      errorPolicy: 'all',
      fetchPolicy: 'cache-and-network',
    },
    query: {
      errorPolicy: 'all',
      fetchPolicy: 'cache-first',
    },
  },
});
```

## 🎯 Query Optimization

### 1. Field Selection
```graphql
# ❌ Over-fetching - getting unnecessary fields
query GetUserProfile($userId: ID!) {
  user(id: $userId) {
    id
    name
    email
    avatar
    bio
    posts {
      id
      title
      content
      createdAt
      author {
        id
        name
        email
        avatar
        bio
      }
      comments {
        id
        content
        author {
          id
          name
          email
          avatar
        }
      }
    }
    followers {
      id
      name
      email
      avatar
    }
    following {
      id
      name
      email
      avatar
    }
  }
}

# ✅ Optimized - only get needed fields
query GetUserProfile($userId: ID!) {
  user(id: $userId) {
    id
    name
    avatar
    bio
  }
}

# ✅ Separate query for posts when needed
query GetUserPosts($userId: ID!) {
  user(id: $userId) {
    id
    posts {
      id
      title
      createdAt
      author {
        id
        name
      }
    }
  }
}
```

### 2. Pagination
```graphql
# Cursor-based pagination (recommended)
query GetUsers($first: Int, $after: String) {
  users(first: $first, after: $after) {
    edges {
      node {
        id
        name
        email
      }
      cursor
    }
    pageInfo {
      hasNextPage
      hasPreviousPage
      startCursor
      endCursor
    }
  }
}

# Offset-based pagination
query GetUsers($limit: Int, $offset: Int) {
  users(limit: $limit, offset: $offset) {
    id
    name
    email
    totalCount
  }
}
```

### 3. Fragments
```graphql
# Define reusable fragments
fragment UserBasicInfo on User {
  id
  name
  email
  avatar
}

fragment UserDetailedInfo on User {
  ...UserBasicInfo
  bio
  createdAt
  followersCount
  followingCount
}

fragment PostInfo on Post {
  id
  title
  content
  createdAt
  author {
    ...UserBasicInfo
  }
}

# Use fragments in queries
query GetUserPosts($userId: ID!) {
  user(id: $userId) {
    ...UserDetailedInfo
    posts {
      ...PostInfo
    }
  }
}
```

## 🔧 Apollo Client Optimization

### Cache Configuration
```javascript
// cache-config.js
import { InMemoryCache, makeVar } from '@apollo/client';

// Reactive variables for global state
export const isLoggedInVar = makeVar(false);
export const currentUserVar = makeVar(null);

export const cache = new InMemoryCache({
  typePolicies: {
    Query: {
      fields: {
        isLoggedIn: {
          read() {
            return isLoggedInVar();
          },
        },
        currentUser: {
          read() {
            return currentUserVar();
          },
        },
        users: {
          keyArgs: ['filter', 'sort'],
          merge(existing, incoming, { args }) {
            if (args?.offset === 0) {
              return incoming;
            }
            return {
              ...incoming,
              edges: [...(existing?.edges || []), ...incoming.edges],
            };
          },
        },
        posts: {
          keyArgs: ['userId', 'filter'],
          merge(existing, incoming) {
            return {
              ...incoming,
              edges: [...(existing?.edges || []), ...incoming.edges],
            };
          },
        },
      },
    },
    User: {
      fields: {
        posts: {
          merge(existing, incoming) {
            return incoming;
          },
        },
      },
    },
  },
});
```

### Query Hooks with Optimization
```javascript
// hooks/useOptimizedQueries.js
import { useQuery, useLazyQuery, useMutation } from '@apollo/client';
import { GET_USERS, GET_USER, CREATE_USER, UPDATE_USER } from '../queries/users';

// Optimized user list query
export function useUsers(options = {}) {
  const { 
    first = 20, 
    after, 
    filter, 
    sort,
    fetchPolicy = 'cache-first',
    ...restOptions 
  } = options;

  return useQuery(GET_USERS, {
    variables: { first, after, filter, sort },
    fetchPolicy,
    notifyOnNetworkStatusChange: true,
    ...restOptions,
  });
}

// Lazy query for user details
export function useLazyUser() {
  return useLazyQuery(GET_USER, {
    fetchPolicy: 'cache-and-network',
    errorPolicy: 'all',
  });
}

// Optimistic mutations
export function useCreateUser() {
  const [createUser, { loading, error }] = useMutation(CREATE_USER, {
    update: (cache, { data }) => {
      // Update cache optimistically
      const existingUsers = cache.readQuery({
        query: GET_USERS,
        variables: { first: 20 },
      });

      cache.writeQuery({
        query: GET_USERS,
        variables: { first: 20 },
        data: {
          users: {
            ...existingUsers.users,
            edges: [
              { node: data.createUser, __typename: 'UserEdge' },
              ...existingUsers.users.edges,
            ],
          },
        },
      });
    },
    optimisticResponse: {
      createUser: {
        id: 'temp-id',
        name: 'Loading...',
        email: '',
        __typename: 'User',
      },
    },
  });

  return { createUser, loading, error };
}
```

### Subscription Optimization
```javascript
// subscriptions.js
import { useSubscription } from '@apollo/client';

const USER_UPDATED = gql`
  subscription UserUpdated($userId: ID!) {
    userUpdated(userId: $userId) {
      id
      name
      email
      avatar
    }
  }
`;

export function useUserSubscription(userId) {
  return useSubscription(USER_UPDATED, {
    variables: { userId },
    skip: !userId,
    onData: ({ client, data }) => {
      // Update cache with new data
      client.writeQuery({
        query: GET_USER,
        variables: { id: userId },
        data: { user: data.userUpdated },
      });
    },
  });
}
```

## 🎯 Advanced Optimization Techniques

### 1. Query Deduplication
```javascript
// Custom query deduplication
class QueryDeduplicator {
  constructor() {
    this.pendingQueries = new Map();
  }

  deduplicate(query, variables) {
    const key = JSON.stringify({ query, variables });
    
    if (this.pendingQueries.has(key)) {
      return this.pendingQueries.get(key);
    }

    const promise = apolloClient.query({ query, variables })
      .finally(() => {
        this.pendingQueries.delete(key);
      });

    this.pendingQueries.set(key, promise);
    return promise;
  }
}

const deduplicator = new QueryDeduplicator();

export function useDeduplicatedQuery(query, options = {}) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);

  useEffect(() => {
    setLoading(true);
    deduplicator.deduplicate(query, options.variables)
      .then(result => {
        setData(result.data);
        setError(null);
      })
      .catch(err => setError(err))
      .finally(() => setLoading(false));
  }, [query, options.variables]);

  return { data, loading, error };
}
```

### 2. Query Batching
```javascript
// Batch multiple queries
const BATCH_QUERIES = gql`
  query BatchQueries($userIds: [ID!]!) {
    users: nodes(ids: $userIds) {
      ... on User {
        id
        name
        email
        avatar
      }
    }
  }
`;

export function useBatchUsers(userIds) {
  return useQuery(BATCH_QUERIES, {
    variables: { userIds },
    skip: !userIds.length,
    fetchPolicy: 'cache-first',
  });
}
```

### 3. Field Policies for Performance
```javascript
// cache-policies.js
export const cachePolicies = {
  typePolicies: {
    Query: {
      fields: {
        // Normalize user queries
        user: {
          keyArgs: ['id'],
          merge(existing, incoming) {
            return incoming;
          },
        },
        // Handle paginated lists
        users: {
          keyArgs: ['filter', 'sort', 'search'],
          merge(existing, incoming, { args }) {
            if (args?.after) {
              return {
                ...incoming,
                edges: [...(existing?.edges || []), ...incoming.edges],
              };
            }
            return incoming;
          },
        },
        // Cache search results separately
        searchUsers: {
          keyArgs: ['query', 'limit'],
          merge(existing, incoming) {
            return incoming;
          },
        },
      },
    },
    User: {
      fields: {
        // Normalize posts relationship
        posts: {
          merge(existing, incoming) {
            return incoming;
          },
        },
        // Compute derived fields
        fullName: {
          read(existing, { readField }) {
            const firstName = readField('firstName');
            const lastName = readField('lastName');
            return `${firstName} ${lastName}`;
          },
        },
      },
    },
  },
};
```

## 🔧 Performance Monitoring

### Query Performance Tracking
```javascript
// performance-monitor.js
class GraphQLPerformanceMonitor {
  constructor() {
    this.metrics = new Map();
  }

  startTracking(queryName) {
    this.metrics.set(queryName, {
      startTime: performance.now(),
      queryName,
    });
  }

  endTracking(queryName, success = true) {
    const metric = this.metrics.get(queryName);
    if (!metric) return;

    const duration = performance.now() - metric.startTime;
    
    const finalMetric = {
      ...metric,
      duration,
      success,
      timestamp: Date.now(),
    };

    this.metrics.delete(queryName);
    
    // Send to analytics
    this.sendToAnalytics(finalMetric);
    
    // Log slow queries
    if (duration > 1000) {
      console.warn(`Slow GraphQL query: ${queryName} took ${duration}ms`);
    }
  }

  sendToAnalytics(metric) {
    if (window.gtag) {
      gtag('event', 'graphql_query', {
        event_category: 'performance',
        event_label: metric.queryName,
        value: Math.round(metric.duration),
      });
    }
  }
}

const performanceMonitor = new GraphQLPerformanceMonitor();

// Apollo Client link for performance monitoring
import { ApolloLink } from '@apollo/client';

const performanceLink = new ApolloLink((operation, forward) => {
  const queryName = operation.operationName || 'Unknown';
  
  performanceMonitor.startTracking(queryName);
  
  return forward(operation).map(result => {
    performanceMonitor.endTracking(queryName, !result.errors);
    return result;
  });
});
```

### Cache Hit Rate Monitoring
```javascript
// cache-monitor.js
class CacheMonitor {
  constructor() {
    this.hits = 0;
    this.misses = 0;
  }

  recordHit() {
    this.hits++;
  }

  recordMiss() {
    this.misses++;
  }

  getHitRate() {
    const total = this.hits + this.misses;
    return total > 0 ? this.hits / total : 0;
  }

  getMetrics() {
    return {
      hits: this.hits,
      misses: this.misses,
      hitRate: this.getHitRate(),
    };
  }
}

const cacheMonitor = new CacheMonitor();

// Custom cache with monitoring
const monitoredCache = new InMemoryCache({
  ...cachePolicies,
  // Override read method to track cache hits
  read: function(options) {
    const result = InMemoryCache.prototype.read.call(this, options);
    if (result) {
      cacheMonitor.recordHit();
    } else {
      cacheMonitor.recordMiss();
    }
    return result;
  },
});
```

## 🚨 Common Issues & Solutions

### 1. N+1 Query Problem
```graphql
# ❌ Problem: N+1 queries
query GetPosts {
  posts {
    id
    title
    author {
      id
      name  # This causes N+1 queries
    }
  }
}

# ✅ Solution: Fetch all data in one query
query GetPosts {
  posts {
    id
    title
    authorId
  }
  users {
    id
    name
  }
}

# ✅ Alternative: Use DataLoader on server
query GetPosts {
  posts {
    id
    title
    author {
      id
      name  # DataLoader batches these requests
    }
  }
}
```

### 2. Over-fetching
```graphql
# ❌ Problem: Fetching too much data
query GetUserProfile($userId: ID!) {
  user(id: $userId) {
    id
    name
    email
    avatar
    bio
    posts {
      id
      title
      content
      createdAt
      comments {
        id
        content
        author {
          id
          name
          email
        }
      }
    }
    followers {
      id
      name
      email
      posts {
        id
        title
      }
    }
  }
}

# ✅ Solution: Split into focused queries
query GetUserBasicInfo($userId: ID!) {
  user(id: $userId) {
    id
    name
    avatar
    bio
  }
}

query GetUserPosts($userId: ID!) {
  user(id: $userId) {
    id
    posts {
      id
      title
      createdAt
    }
  }
}
```

### 3. Cache Invalidation
```javascript
// ❌ Problem: Manual cache updates are error-prone
const updateUser = useMutation(UPDATE_USER, {
  update: (cache, { data }) => {
    // Manual cache manipulation - error-prone
    cache.writeQuery({
      query: GET_USER,
      variables: { id: data.updateUser.id },
      data: { user: data.updateUser },
    });
  },
});

// ✅ Solution: Use cache.evict for automatic updates
const updateUser = useMutation(UPDATE_USER, {
  update: (cache, { data }) => {
    // Evict the user to force refetch
    cache.evict({
      id: cache.identify(data.updateUser),
    });
    cache.gc();
  },
});
```

### 4. Memory Leaks
```javascript
// ❌ Problem: Subscriptions not cleaned up
useEffect(() => {
  const subscription = apolloClient.subscribe({
    query: USER_UPDATED,
    variables: { userId },
  }).subscribe({
    next: (data) => {
      // Handle update
    },
  });
  
  // Missing cleanup
}, [userId]);

// ✅ Solution: Proper cleanup
useEffect(() => {
  const subscription = apolloClient.subscribe({
    query: USER_UPDATED,
    variables: { userId },
  }).subscribe({
    next: (data) => {
      // Handle update
    },
  });
  
  return () => subscription.unsubscribe();
}, [userId]);
```

## 📚 Additional Resources

- [Apollo Client Documentation](https://www.apollographql.com/docs/react/)
- [GraphQL Best Practices](https://graphql.org/learn/best-practices/)
- [Relay Documentation](https://relay.dev/)
- [GraphQL Performance Guide](https://graphql.org/learn/thinking-in-graphs/)
- [GraphQL Caching Strategies](https://www.apollographql.com/docs/react/caching/cache-configuration/)
