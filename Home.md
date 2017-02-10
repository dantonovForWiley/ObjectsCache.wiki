# ObjectsCache project

## Task for interview

Create a configurable two-level cache (for caching Objects).

Level 1 is memory, level 2 is filesystem.

Config params should let one specify the cache strategies and max sizes of level 1 and 2

## Implementation details

### CachedObject
> Top level interface. Representation of the cached object.

Instance of `CachedObject` will be used to get stored object from cache
### ObjectsCache
> Top level interface. Representation of the cache.

Instance of `ObjectsCache` will be used to cache objects
### Cache
> Interface for particular cache implementation.

`ObjectsCache` will have underlying set of `Cache` instances - cache levels. 
### CacheHierarchy
> Interface to represent `Cache` levels

Implementation will provide a list of `Cache` instances. Firt element - the top level cache. Next cache in the sequense is 'slower' that previous one.
### ConfigurationValue 
> Interface to represent one of the `Cache` property or limitation/constraint.

It has a `warning level` - the level of 'attention' that shoult be payed for it.
Each `ConfigurationValue` has a 'current state' - current value of this property, and 'specia state'. Special state describes a case when this property is mentioned as 'violated'.

'ConfigurationValue' can present its current and special state.
'ConfigurationValue' has a method `boolean isResponding();`. `True` means the value is fine. `False` means the value is 'violated'.


**Example**
The size of the cache may be described as a `ConfigurationValue`:
* current state will present current cache size
* special state will present the max cache size
* warning level should be 'Critical' to indicate this is a strong limitation for the cach
* `isResponding()` method should return `False` when current cache size will be more or equals max size for this cache.

**NOTE**
'interface Checker<T>' implements a method to check if the current state is fine for the 'ConfigurationValue' or not.

Each `Cache` can provide a set of its 'ConfigurationValue' properties.
### ObjectCacheStrategy
> Interface representing cache strategy

It implements a logic:
* where to store a new object (in 'CacheHierarchy')
* how to move objects inside 'CacheHierarchy' - how to reallocate obejcts in underlying caches



