**Namespace:**

```C#
namespace SeriousLib.Attributes
```

### ListToPopup

**Description:**

Attribute **ListToPopup** allow create Popup menu in inspector from List<string> collection.

**Requirements:**

`ISerializationCallbackReceiver` interface required for correct serialization.

**Example:**

```C#
// Required vars
public static List<string> tmpAllKeys;
[HideInInspector] public List<string> allKeys;
```

```C#
// string field with attribute, TextLocalizer - class name
[SerializeField]
[ListToPopup(typeof(TextLocalizer), "tmpAllKeys")]
private string key;
```

```C#
// ISerializationCallbackReceiver method
public void OnBeforeSerialize()
{
    UpdateKeys();
}
```

```C#
// Optional update on each component validate
public void OnValidate()
{
    UpdateKeys();
}
```

```C#
// Fill List with string values to show in inspector
[ContextMenu("Update keys")]
public void UpdateKeys()
{
    allKeys = LocalizationData.instance.GetAllKeys();
    tmpAllKeys = allKeys;
}
```