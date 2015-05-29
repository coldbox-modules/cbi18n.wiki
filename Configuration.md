You have a i18n configuration structure in your [ConfigurationCFC](http://wiki.coldbox.org/wiki/ConfigurationCFC.cfm) that you will use to set the default language for each user, where locale information is stored, what resource bundle to load by default and more.

| Key | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| defaultResourceBundle  | relative path  | false | --- | The base path of where resource bundles will be stored and the initial name of the default resource bundle to load. Ex: includes/i18n/main means that the name of the resource bundles will start with main_language_countrycode. |
| defaultLocale | string | false | --- | The default locale to give users when hitting your application. Please remember that this is using standard java locale syntax. Some examples are es_SV, es_DO. This value gets appended to the default resource bundle setting to define the default language property file to load: includes/main_en_US.properties. So make sure your files are in the following format: <br> `{name}_{java standard locale}.properties` |
| localStorage | string | false | session | This is where the framework will store the client's locale in order to track them and you have three possibilities:<ul><li>session</li><li>client</li><li>cookie</li><li>request</li> |  
| unknownTranslation | string | false | --- | A setting used by the resource bundle plugin whenever a translation cannot be found. Instead of returning the default bogus _UNKNOWN_, you can choose your own string to return. |

```javascript
//i18n & Localization
i18n = {
	defaultResourceBundle = "includes/i18n/main",
	defaultLocale = "en_US",
	localeStorage = "cookie",
	unknownTranslation = "**NOT FOUND**"		
};
```

The code above will tell the framework to load the resource bundle main for locale en_US and save the user locale information in the cookie scope. The framework loads any default resource bundle into your application settings and then it is then up to you (DEVELOPER) to code the necessary hooks for internationalization. The last element is the UnknownTranslation element that is used in the resource bundles plugin. If a resource is asked for that does not exist in the bundle, this element contents will be used or if not declared, the default of UNKOWN_TRANSLATION will be used.