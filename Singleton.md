**Namespace:**

```C#
namespace SeriousLib.Singleton
```

# SingletonMono

## Description

Generic Singleton pattern realization, allows creating component that will be available from scene to scene, first, one will not be destroyed, next one will be destroyed.

## API

```C#
public class SingletonMono<T> : MonoBehaviour where T : MonoBehaviour

//Using example:
public class LocalizationData : SingletonMono<LocalizationData>
```