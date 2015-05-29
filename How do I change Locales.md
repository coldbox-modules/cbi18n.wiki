Well, it would not make any sense to use i18n for just one locale, would it? That is why you need to be able to change the framework's locale programmatically. You can do this in two ways:

1. Using the i18n plugin and calling the setfwLocale() method.
2. Using the i18n plugin instance that you loaded into the application scope (or any scope you loaded it in) and calling the setfwLocale method on it.

Below you can see an example taken from the samples gallery:

```javascript
<cffunction name="doChangeLocale" access="public" returntype="void" output="false">

  <cfargument name="event" type="any">
  <---  Change Locale --->
  <cfset getPlugin("i18n").setfwLocale(event.getValue("locale"))>
  <cfset event.setNextEvent('main.home')>
</cffunction>
```
It calls the plugin instance and tells it to load the locale submitted. If an incorrect or unsupported locale (by the JVM) then the framework will throw an invalid locale exception.




