**Namespace:**

```C#
namespace SeriousLib.Input
```

### MouseInputReader

**Description:**

Singleton to read and react to mouse Inputs based on observer pattern (Uses Actions)

**Usage:**

Add into the scene to work with it. Don't add it inside another parent object.

**API:**

```C#
// Class name
public class MouseInputReader : SingletonMono<MouseInputReader>
```

```C#
// Actions returns mouse position on screen
// On Mouse Button Down
public static Action<Vector3> onMouseLeftButtonDown;
public static Action<Vector3> onMouseRightButtonDown;

// On Mouse Button Up
public static Action<Vector3> onMouseLeftButtonUp;
public static Action<Vector3> onMouseRightButtonUp;

// On Mouse Button
public static Action<Vector3> onMouseLeftButton;
public static Action<Vector3> onMouseRightButton;
```