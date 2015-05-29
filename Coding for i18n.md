Now that you have completed the initialization of the i18n settings in the configuration file, you are ready to code for them. There are several methods that are available to all handlers, plugins, interceptors, layouts and views that deal with i18n via the super type class. You can use these methods directly or go to the i18n plugin directly if you are using them in your model.

* getFWLocale() - Get the current user's locale from the locale storage
* setFWLocale( valid_locale ) - Set the current user's locale, internally it uses the locale storage assigned
* getResource(resource, [default], [locale], [values]) - Get a language resource from the default user's locale or a specific locale and even do array/struct/string replacements via positional or named {} patterns: {1}, {2}, {username}, {lastName}

We would recommend you visit the [API Docs](http://apidocs.coldbox.org/) for the latest methods and arguments.

```javascript
Your locale is #getFwLocale()#!

// localized button
#html.submitButton(value=getResource('btn.submit'))#

// Localized string with replacements via arrays
#html.h2( getResource(resource="txt.hello", values=[ "Luis", "Majano" ] ) )#
// txt.hello resource
txt.hello="Hello Mr {1} {2}! I hope you have an awesome day Mr. {2}!"

// Localized string with replacements via structs
#html.h2( getResource(resource="txt.hello", values={ name="Luis", age="35" } ) )#
// txt.hello resource
txt.hello="Hello Mr {name}! You are {age} years old today!"


// function change a user's locale
function changeLocale(event,rc,prc){
	setFwlocale( rc.locale );
	setNextEvent( 'home' );
}
```

> **INFO**  Please note that the i18N plugin is a singleton object and lives throughout your entire application span. 
 
A common practice for localized applications is to store a reference to the *i18n* plugin object in the prc scope for easy access throughout your application so you are not constantly calling *getPlugin("i18n")* all over the place if you need to rely heavily on i18n methods. This is a performance optimization best practice.

```javascript
function onRequestStart(event,rc,prc){
	// store plugin reference in private scope for access
	prc.i18n = getPlugin("i18n");
}
```

You can then use this utility for i18n specific methods anywhere in your layouts and views, below is a simple example:

```javascript
<cfoutput >
<strong>Locale:</strong> <br />#prc.i18n.getFWLocale()#<br />
<strong>Language:</strong> <br />#prc.i18n.getFWLanguage()#<br />
<strong>Language Code:</strong> <br />#prc.i18n.getFWLanguageCode()#<br />
<strong>Language ISO3 Code:</strong> <br />#prc.i18n.getFWISO3LanguageCode()#<br />


<strong>Country:</strong> <br />#prc.i18n.getFWCountry()#<br />
<strong>Country Code:</strong> <br />#prc.i18n.getFWCountryCode()#<br />
<strong>Country ISO3 Code3:</strong> <br />#prc.i18n.getFWISO3CountryCode()#<br />


<strong>TimeZone:</strong> <br />#prc.i18n.getServerTZ()#<br />
<strong>i18nDateFormat:</strong> <br />#prc.i18n.i18nDateFormat(prc.i18n.toEpoch(now()),1)#<br />
<strong>i18nTimeFormat:</strong> <br />#prc.i18n.i18nTimeFormat(prc.i18n.toEpoch(now()),2)#<br />
<hr>
<strong>I18NUtilVersion:</strong> <br />#prc.i18n.getVersion().I18NUtilVersion#<br>
<strong>I18NUtilDate:</strong> <br />#prc.i18n.dateLocaleFormat(prc.i18n.getVersion().I18NUtilDate)#<br>
<strong>Java version:</strong> <br />#prc.i18n.getVersion().javaVersion#<br>
</cfoutput>
```

> **INFO** There are tons of great utility methods in the i18n plugin that will allow you to work with localization and internationalization. Please view them via the API Docs for the latest methods and arguments. 

 