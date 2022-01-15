**Namespace:**
```C#
namespace SeriousLib.Coordinates
```

### Coordinates class

**Description:**

This class allows getting different coordinates between screen position and world position.

**Examples:**

```C#
// Get world position under the mouse cursor
public static Vector3 GetWorldPosition()
```
```C#
// Get world coordinates based on screen coordinates and main scene camera
public static Vector3 GetWorldPosition(Vector3 screenPosition)
```
```C#
// Get world coordinates based on screen coordinates and specific camera
public static Vector3 GetWorldPosition(Camera cam, Vector3 screenPosition)
```
```C#
// Return true if mouse pointer over Unity UI Object
public static bool isPointerOverUI()
```