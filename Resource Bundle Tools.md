* A great utility that I have found is [Attesoro](http://attesoro.org/), which can help you build your resource bundles. It is also included with ColdBox
* Eclipse Resource Bundle Editor Plugin: http://sourceforge.net/projects/eclipse-rbe/ is another FANTASTIC editor for eclipse.
* IBM's [Resource Bundle Manager](http://www-306.ibm.com/software/globalization/icu/rbmanager.jsp) which is awesome too.

Below you can see some screenshots of the eclipse resource bundle editor plugin. I really recommend this tool also

```javascript
<div align="center">
 <img src="http://sourceforge.net/dbimage.php?id=29500">
 <img src="http://sourceforge.net/dbimage.php?id=29496">
 <img src="http://sourceforge.net/dbimage.php?id=29494">
</div>
```

> **INFO** Make sure your files are all utf-8 encoding. It's also good i18n practice to liberally use cfprocessingdirective

Here is a simple example of how to use the getResource() method:

```javascript
<p>??</p>
	<h2>#getresource("about")# ColdBox </h2>
	<p>#getResource("aboutcoldbox")# </p>
</div>
```

It makes a call to the getResource method with a key to retrieve. ColdBox then retrieves the appropriate key from the loaded resource bundle. If no key is found it will return an _UNKNOWNTRANSLATION value.