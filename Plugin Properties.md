The i18n plugin relies on some properties for operation that are setup by default from your application settings. However, you can change them at runtime or retrieve them as necessary. Please note that all the properties below have an appropriate getter and setter:

* localeStorage : The storage being used for storing locale information about users
* defaultLocale : The default locale of your application
* defaultResourceBundle : The default resource bundle location (if any, else blank)
* RBundles : The struct reference to the RBundles setting in your application configuration that stores all translations