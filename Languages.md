This page lists all the publicly available variations of Reflex's default, `ModernBlue`, theme.

[『 Click here if you are looking for details about Reflex's **themes system** instead. 』](https://github.com/MeGysssTaa/ReflexIssueTracker/wiki/Themes)


# Default Languages List

* English **(EN)**
* Russian **(RU)**
* German **(DE)**
* Japanese **(JA)**
* Vietnamese **(VI)**
* Portuguese (Brazil) **(pt-BR)**
* Simplified Chinese (China) **(zh-CN)**
* Traditional Chinese (Taiwan) **(zh-TW)**
* Spanish **(ES)**
* Polish **(PL)**
* Norwegian **(NO)**
* Italian **(IT)**
* Croatian/Serbian/Hungarian **(HR)**


# How to change Reflex's language?

Languages are basically just **[themes](https://github.com/MeGysssTaa/ReflexIssueTracker/wiki/Themes)**. This means they are switched the same way. In Reflex's config (`../plugins/Reflex/config.yml`), in section `general`, there is an option named `theme`, which is exactly what we are looking for. Set it to:

```yaml
...
general:
  ...
  theme: 'ModernBlue_LANG'
  ...
```

Don't forget to change **`LANG`** to the code of the language you wish to use (all languages' codes are written near the respective language names in the list above, for example, "Russian **(RU)** → language code is `RU` here)!