**Namespace:**

```C#
namespace SeriousLib.UI
```

# UIScreen
## Description
Base class for representing a GUI screen

## API
```C#
// Actions
public Action<IUIScreen> OnShow
public Action<IUIScreen> OnHide

// Reference to gameobject
public GameObject go

// Screen methods
public virtual void ShowScreen()
public virtual void HideScreen()
public virtual void Init()
```

# UIScreensManager

## Description
Contains all settings for screen system, and control methods.

## API
```C#
public List<UIScreen> screens = new List<UIScreen>();
public bool showWarnings

public void HideAllScreens()
```

# ScreensHelper

## Description
Allow show hide screens by using screen type

## API
```C#
public class ScreensHelper<T> : System.Object where T : UIScreen

public static IUIScreen GetScreen()
public static void Show(bool needToHideOther = true)
public static void Hide()
```

## Example
```C#
ScreensHelper<MainMenu>.Show()
```