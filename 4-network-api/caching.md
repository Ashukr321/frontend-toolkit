# Caching Strategies Guide

Effective caching is crucial for frontend performance. This guide covers React Query, SWR, Apollo Client, and other caching solutions for optimal data management and user experience.

## 🚀 Getting Started

### Popular Caching Libraries
```bash
# React Query (TanStack Query)
npm install @tanstack/react-query @tanstack/react-query-devtools

# SWR
npm install swr

# Apollo Client (GraphQL)
npm install @apollo/client graphql

# Zustand (State Management)
npm install zustand
```

### Quick Setup Comparison
```javascript
// React Query
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';

// SWR
import { SWRConfig } from 'swr';

// Apollo Client
import { ApolloClient, InMemoryCache, ApolloProvider } from '@apollo/client';
```

## ⚙️ React Query (TanStack Query)

### Basic Setup
```javascript
// queryClient.js
import { QueryClient } from '@tanstack/react-query';

export const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 5 * 60 * 1000, // 5 minutes
      cacheTime: 10 * 60 * 1000, // 10 minutes
      retry: 3,
      refetchOnWindowFocus: false,
      refetchOnReconnect: true,
    },
    mutations: {
      retry: 1,
    },
  },
});
```

### Query Hooks
```javascript
// hooks/useUsers.js
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';

// Fetch users
export function useUsers() {
  return useQuery({
    queryKey: ['users'],
    queryFn: async () => {
      const response = await fetch('/api/users');
      if (!response.ok) throw new Error('Failed to fetch users');
      return response.json();
    },
    staleTime: 5 * 60 * 1000,
  });
}

// Fetch single user
export function useUser(userId) {
  return useQuery({
    queryKey: ['users', userId],
    queryFn: async () => {
      const response = await fetch(`/api/users/${userId}`);
      if (!response.ok) throw new Error('Failed to fetch user');
      return response.json();
    },
    enabled: !!userId,
  });
}

// Create user mutation
export function useCreateUser() {
  const queryClient = useQueryClient();
  
  return useMutation({
    mutationFn: async (userData) => {
      const response = await fetch('/api/users', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(userData),
      });
      if (!response.ok) throw new Error('Failed to create user');
      return response.json();
    },
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['users'] });
    },
  });
}

// Update user mutation
export function useUpdateUser() {
  const queryClient = useQueryClient();
  
  return useMutation({
    mutationFn: async ({ userId, userData }) => {
      const response = await fetch(`/api/users/${userId}`, {
        method: 'PUT',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(userData),
      });
      if (!response.ok) throw new Error('Failed to update user');
      return response.json();
    },
    onMutate: async ({ userId, userData }) => {
      // Optimistic update
      await queryClient.cancelQueries({ queryKey: ['users', userId] });
      
      const previousUser = queryClient.getQueryData(['users', userId]);
      queryClient.setQueryData(['users', userId], { ...previousUser, ...userData });
      
      return { previousUser };
    },
    onError: (err, { userId }, context) => {
      // Rollback on error
      queryClient.setQueryData(['users', userId], context.previousUser);
    },
    onSettled: (data, error, { userId }) => {
      queryClient.invalidateQueries({ queryKey: ['users', userId] });
    },
  });
}
```

### Advanced Patterns
```javascript
// Infinite queries for pagination
export function useInfiniteUsers() {
  return useInfiniteQuery({
    queryKey: ['users', 'infinite'],
    queryFn: async ({ pageParam = 0 }) => {
      const response = await fetch(`/api/users?page=${pageParam}&limit=20`);
      if (!response.ok) throw new Error('Failed to fetch users');
      return response.json();
    },
    getNextPageParam: (lastPage) => lastPage.nextPage,
    staleTime: 5 * 60 * 1000,
  });
}

// Dependent queries
export function useUserProfile(userId) {
  const { data: user } = useUser(userId);
  
  return useQuery({
    queryKey: ['user-profile', userId],
    queryFn: async () => {
      const response = await fetch(`/api/users/${userId}/profile`);
      return response.json();
    },
    enabled: !!user, // Only run when user exists
  });
}

// Background refetching
export function useRealTimeUsers() {
  return useQuery({
    queryKey: ['users'],
    queryFn: fetchUsers,
    refetchInterval: 30000, // Refetch every 30 seconds
    refetchIntervalInBackground: true,
  });
}
```

## 🎯 SWR (Stale-While-Revalidate)

### Basic Setup
```javascript
// swrConfig.js
import { SWRConfig } from 'swr';

export const swrConfig = {
  refreshInterval: 0,
  revalidateOnFocus: false,
  revalidateOnReconnect: true,
  dedupingInterval: 2000,
  errorRetryCount: 3,
  errorRetryInterval: 5000,
  fetcher: async (url) => {
    const response = await fetch(url);
    if (!response.ok) throw new Error('Failed to fetch');
    return response.json();
  },
};
```

### SWR Hooks
```javascript
// hooks/useSWRUsers.js
import useSWR from 'swr';
import useSWRMutation from 'swr/mutation';

// Fetch users
export function useUsers() {
  const { data, error, isLoading, mutate } = useSWR('/api/users', {
    revalidateOnFocus: false,
    dedupingInterval: 2000,
  });
  
  return {
    users: data,
    isLoading,
    error,
    refresh: mutate,
  };
}

// Fetch single user
export function useUser(userId) {
  const { data, error, isLoading } = useSWR(
    userId ? `/api/users/${userId}` : null,
    {
      revalidateOnFocus: false,
    }
  );
  
  return {
    user: data,
    isLoading,
    error,
  };
}

// Create user mutation
export function useCreateUser() {
  const { trigger, isMutating } = useSWRMutation(
    '/api/users',
    async (url, { arg }) => {
      const response = await fetch(url, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(arg),
      });
      if (!response.ok) throw new Error('Failed to create user');
      return response.json();
    }
  );
  
  return {
    createUser: trigger,
    isCreating: isMutating,
  };
}

// Optimistic updates
export function useOptimisticUpdate() {
  const { data, mutate } = useSWR('/api/users');
  
  const updateUser = async (userId, updates) => {
    // Optimistic update
    const optimisticData = data.map(user => 
      user.id === userId ? { ...user, ...updates } : user
    );
    
    mutate(optimisticData, false); // Update cache immediately
    
    try {
      const response = await fetch(`/api/users/${userId}`, {
        method: 'PUT',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(updates),
      });
      
      if (!response.ok) throw new Error('Failed to update');
      
      // Revalidate with server data
      mutate();
    } catch (error) {
      // Rollback on error
      mutate(data);
      throw error;
    }
  };
  
  return { updateUser };
}
```

## 🔧 Apollo Client (GraphQL)

### Setup
```javascript
// apolloClient.js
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

### GraphQL Queries and Mutations
```javascript
// queries/users.js
import { gql } from '@apollo/client';

export const GET_USERS = gql`
  query GetUsers($limit: Int, $offset: Int) {
    users(limit: $limit, offset: $offset) {
      id
      name
      email
      createdAt
    }
  }
`;

export const GET_USER = gql`
  query GetUser($id: ID!) {
    user(id: $id) {
      id
      name
      email
      profile {
        bio
        avatar
      }
    }
  }
`;

export const CREATE_USER = gql`
  mutation CreateUser($input: CreateUserInput!) {
    createUser(input: $input) {
      id
      name
      email
    }
  }
`;

export const UPDATE_USER = gql`
  mutation UpdateUser($id: ID!, $input: UpdateUserInput!) {
    updateUser(id: $id, input: $input) {
      id
      name
      email
    }
  }
`;
```

### Apollo Hooks
```javascript
// hooks/useApolloUsers.js
import { useQuery, useMutation } from '@apollo/client';
import { GET_USERS, GET_USER, CREATE_USER, UPDATE_USER } from '../queries/users';

export function useUsers(limit = 20, offset = 0) {
  const { data, loading, error, fetchMore } = useQuery(GET_USERS, {
    variables: { limit, offset },
    notifyOnNetworkStatusChange: true,
  });
  
  return {
    users: data?.users || [],
    loading,
    error,
    loadMore: () => fetchMore({
      variables: { offset: data?.users?.length || 0 },
      updateQuery: (prev, { fetchMoreResult }) => {
        if (!fetchMoreResult) return prev;
        return {
          users: [...prev.users, ...fetchMoreResult.users],
        };
      },
    }),
  };
}

export function useUser(userId) {
  const { data, loading, error } = useQuery(GET_USER, {
    variables: { id: userId },
    skip: !userId,
  });
  
  return {
    user: data?.user,
    loading,
    error,
  };
}

export function useCreateUser() {
  const [createUser, { loading, error }] = useMutation(CREATE_USER, {
    update: (cache, { data }) => {
      const existingUsers = cache.readQuery({ query: GET_USERS });
      cache.writeQuery({
        query: GET_USERS,
        data: {
          users: [...existingUsers.users, data.createUser],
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
  
  return {
    createUser,
    loading,
    error,
  };
}
```

## 🎯 Advanced Caching Patterns

### Request Deduplication
```javascript
// Custom deduplication with React Query
class RequestDeduplicator {
  constructor() {
    this.pendingRequests = new Map();
  }
  
  async deduplicate(key, requestFn) {
    if (this.pendingRequests.has(key)) {
      return this.pendingRequests.get(key);
    }
    
    const promise = requestFn().finally(() => {
      this.pendingRequests.delete(key);
    });
    
    this.pendingRequests.set(key, promise);
    return promise;
  }
}

const deduplicator = new RequestDeduplicator();

export function useDeduplicatedQuery(queryKey, queryFn) {
  return useQuery({
    queryKey,
    queryFn: () => deduplicator.deduplicate(queryKey.join('-'), queryFn),
  });
}
```

### Cache Invalidation Strategies
```javascript
// Smart cache invalidation
export function useSmartInvalidation() {
  const queryClient = useQueryClient();
  
  const invalidateRelatedQueries = (baseKey, relatedKeys) => {
    // Invalidate base query
    queryClient.invalidateQueries({ queryKey: baseKey });
    
    // Invalidate related queries
    relatedKeys.forEach(key => {
      queryClient.invalidateQueries({ queryKey: key });
    });
  };
  
  const partialUpdate = (queryKey, updater) => {
    queryClient.setQueryData(queryKey, updater);
  };
  
  return {
    invalidateRelatedQueries,
    partialUpdate,
  };
}
```

### Background Sync
```javascript
// Background sync with React Query
export function useBackgroundSync() {
  const queryClient = useQueryClient();
  
  useEffect(() => {
    const handleVisibilityChange = () => {
      if (document.visibilityState === 'visible') {
        queryClient.invalidateQueries();
      }
    };
    
    const handleOnline = () => {
      queryClient.invalidateQueries();
    };
    
    document.addEventListener('visibilitychange', handleVisibilityChange);
    window.addEventListener('online', handleOnline);
    
    return () => {
      document.removeEventListener('visibilitychange', handleVisibilityChange);
      window.removeEventListener('online', handleOnline);
    };
  }, [queryClient]);
}
```

## 📊 Performance Monitoring

### Cache Hit Rate Monitoring
```javascript
// Cache performance monitoring
class CacheMonitor {
  constructor() {
    this.metrics = {
      hits: 0,
      misses: 0,
      total: 0,
    };
  }
  
  recordHit() {
    this.metrics.hits++;
    this.metrics.total++;
  }
  
  recordMiss() {
    this.metrics.misses++;
    this.metrics.total++;
  }
  
  getHitRate() {
    return this.metrics.total > 0 ? this.metrics.hits / this.metrics.total : 0;
  }
  
  getMetrics() {
    return {
      ...this.metrics,
      hitRate: this.getHitRate(),
    };
  }
}

const cacheMonitor = new CacheMonitor();

// Custom query client with monitoring
export const monitoredQueryClient = new QueryClient({
  defaultOptions: {
    queries: {
      onSuccess: () => cacheMonitor.recordHit(),
      onError: () => cacheMonitor.recordMiss(),
    },
  },
});
```

### Memory Usage Monitoring
```javascript
// Monitor cache memory usage
function monitorCacheMemory() {
  if (performance.memory) {
    const memoryInfo = {
      usedJSHeapSize: performance.memory.usedJSHeapSize,
      totalJSHeapSize: performance.memory.totalJSHeapSize,
      jsHeapSizeLimit: performance.memory.jsHeapSizeLimit,
    };
    
    console.log('Memory usage:', memoryInfo);
    
    // Alert if memory usage is high
    const usagePercentage = memoryInfo.usedJSHeapSize / memoryInfo.jsHeapSizeLimit;
    if (usagePercentage > 0.8) {
      console.warn('High memory usage detected:', usagePercentage);
    }
  }
}

// Monitor every 30 seconds
setInterval(monitorCacheMemory, 30000);
```

## 🚨 Common Issues & Solutions

### 1. Stale Data
```javascript
// ❌ Problem: Stale data in cache
const { data } = useQuery(['users'], fetchUsers, {
  staleTime: Infinity, // Never refetch
});

// ✅ Solution: Appropriate stale time
const { data } = useQuery(['users'], fetchUsers, {
  staleTime: 5 * 60 * 1000, // 5 minutes
  refetchOnWindowFocus: true,
});
```

### 2. Memory Leaks
```javascript
// ❌ Problem: Infinite cache growth
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      cacheTime: Infinity, // Never garbage collect
    },
  },
});

// ✅ Solution: Limited cache time
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      cacheTime: 10 * 60 * 1000, // 10 minutes
    },
  },
});
```

### 3. Race Conditions
```javascript
// ❌ Problem: Race conditions with mutations
const updateUser = useMutation(updateUserFn);
updateUser.mutate({ id: 1, name: 'John' });
updateUser.mutate({ id: 1, name: 'Jane' }); // May overwrite first update

// ✅ Solution: Sequential updates or optimistic updates
const updateUser = useMutation(updateUserFn, {
  onMutate: async (variables) => {
    await queryClient.cancelQueries(['user', variables.id]);
    const previousUser = queryClient.getQueryData(['user', variables.id]);
    queryClient.setQueryData(['user', variables.id], { ...previousUser, ...variables });
    return { previousUser };
  },
});
```

## 📚 Additional Resources

- [React Query Documentation](https://tanstack.com/query/latest)
- [SWR Documentation](https://swr.vercel.app/)
- [Apollo Client Documentation](https://www.apollographql.com/docs/react/)
- [Caching Best Practices](https://web.dev/cache-api-quick-guide/)
