I recommend that you read the [API](http://www.coldbox.org/api) for the resource bundle and the i18 plugin as they contain tons of methods that you can use for your internationalization and localization needs. One such method that is very handy is the formatRBString() method. This method is used in conjunction with the getResource() method. This will allow you to do dynamic text substitutions within resource strings. Wow! That was a mouthful. What does it mean? Well, it means that if you have a resource that looks like this:

```javascript
confirmMessage=Thank you {1} for your recent order. Please call {2} for any suggestions.
```

Then you can actually substitute the {1} and {2} with dynamic data very easily using this formatRBString() method.

* formatRBString(string rbString, any substituteValues)

This method takes in a resource string and substitution values as a simple value or an array of values. So to substitute values, I would do something like:

```javascript
<cfset oRB = getPlugin("resourceBundle")>
<cfset orderDetails = ArrayNew(1)>
<cfset orderDetails[1] = "Luis Majano">
<cfset orderDetails[2] = "1-800-555-5555">

<cfoutput>#oRB.formatRBString(getResource('confirmMessage'),orderDetails)#</cfoutput>
```

