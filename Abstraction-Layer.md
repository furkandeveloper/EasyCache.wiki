## How to customize EasyCache?

Easy Cache use EasyCache.Core package for base operations. This package using can be customize Easy Cache.

> Installation

Install EasyCache.Core from [Nuget](https://www.nuget.org/packages/EasyCache.Core/)

> Table of contents

This package includes;

- Abstractions
     - IEasyCacheService.cs
- Extensions
     - EasyCacheServiceExtension.cs

![EasyCacheCore](https://user-images.githubusercontent.com/47147484/103463501-e1b4d300-4d3d-11eb-8329-737ccee5b2d0.jpg)

> Customization

You can customize it inherited from the IEasyCacheService interface.

### Sample
For Example Memory Cache customization;

```csharp
    public class SampleMemoryCacheManager : IEasyCacheService
    {
        private readonly IMemoryCache memoryCache;

        public SampleMemoryCacheManager(IMemoryCache memoryCache)
        {
            this.memoryCache = memoryCache;
        }
        
        public virtual T Get<T>(string key)
        {
            var data = memoryCache.Get<T>(key);
            if (data == null) return default(T);
            return data;
        }

        public virtual Task<T> GetAsync<T>(string key)
        {
            var data = Task.Run(() => Get<T>(key));
            return data;
        }

        public virtual void Remove<T>(string key)
        {
            memoryCache.Remove(key);
        }

        public virtual Task RemoveAsync<T>(string key)
        {
            Task.Run(() => Remove<T>(key));
            return Task.CompletedTask;
        }

        public virtual void Set<T>(string key, T value, TimeSpan expireTime)
        {
            memoryCache.Set(key, value, expireTime);
        }

        public virtual Task SetAsync<T>(string key, T value, TimeSpan expireTime)
        {
            Task.Run(() => Set<T>(key, value, expireTime));
            return Task.CompletedTask;
        }
    }
```

Finally configure DI container for IEasyCacheService object.

```csharp
services.AddTransient<IEasyCacheService,SampleMemoryCacheManager>();
```
So can be use IEasyCacheSevrice object from Dependency Injection.


