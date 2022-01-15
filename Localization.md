**Namespace:**

```C#
namespace SeriousLib.Localization
```

# LocalizationData

## Description:

Singleton holds all data for localization and basic settings.

## Usage:

Just put it on the scene, don't put it inside another game object.

## Settings:

* **languageByDefault** - your default language if translation not found

* **currentLanguage** - your current language

* **translations** - all text assets with translations

* **autoDetectLanguage** - if checked will set your current Language to the system language

In-text assets use **" := "** to split key and value.

Each line in text file new pair key-value.

Each text file different language.

## API:

```C#
// Get a localized string with key and language
public string GetLocalizedText(string key, SystemLanguage language)

// Get a localized string with the key will find for the current language
public string GetLocalizedText(string key)

// Get all available kays
public List<string> GetAllKeys()
```

## Text asset example:

**English:**
```
HELLO := Hello!
CAT := Cat
DOG := Dog
```

**Russian**
```
HELLO := Здраствуй!
CAT := Кот
DOG := Собака
```

# TextLocalizer

## Description
Unity component that uses to load a text value by key into UnityEngine.UI Text Component

## Usage:
Add Component to the game object that has UnityEngine.UI Text Component, and select localization key from the list.

# TextLocalizerTMPro

## Description
Unity component that uses to load a text value by key into TMPro TextMeshProUGUI Component

## Usage:
Add Component to the game object that has TMPro TextMeshProUGUI Component, and select localization key from the list.
