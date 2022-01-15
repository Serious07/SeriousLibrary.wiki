`namespace SeriousLib.Coordinates`

# Coordinates class

This class allows getting different coordinates between screen position and world position.

**Examples:**

* ```public static Vector3 GetWorldPosition()```
Get world position under the mouse cursor

* ```public static Vector3 GetWorldPosition(Vector3 screenPosition)```
Get world coordinates based on screen coordinates and main scene camera

* ```public static Vector3 GetWorldPosition(Camera cam, Vector3 screenPosition)```
Get world coordinates based on screen coordinates and specific camera

* ```public static bool isPointerOverUI()```
Return true if mouse pointer over Unity UI Object