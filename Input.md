**Namespace:**

```C#
namespace SeriousLib.Input
```

### MouseInputReader

**Description:**

Singleton to read and react to mouse Inputs based on observer pattern (Uses Actions)

**Usage:**

Add into the scene to work with it. Don't add it inside another parent object.

**Example:**

```C#
public class MouseInputReader : SingletonMono<MouseInputReader>
```