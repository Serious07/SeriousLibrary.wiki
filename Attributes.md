# _**namespace SeriousLib.Attributes**_

Attribute **ListToPopup** allow create Popup menu in inspector from List<string> collection.

**Requirements:**

_**ISerializationCallbackReceiver**_ interface required for correct serialization.

**Example:**

public static List<string> tmpAllKeys;
[HideInInspector] public List<string> allKeys;

...

[SerializeField, ListToPopup(typeof(TextLocalizer), "tmpAllKeys")]
private string key;

...

public void OnBeforeSerialize()
{
    UpdateKeys();
}

```public void OnValidate()```
```{```
    ```UpdateKeys();```
```}```

[ContextMenu("Update keys")]
public void UpdateKeys()
{
    allKeys = LocalizationData.instance.GetAllKeys();
    tmpAllKeys = allKeys;
}