* eclipse (not CFEclipse) doesn't add a BOM to UTF-8 encoded files.
* Always use cfprocessingdirective

```javascript
<cfprocessingdirective pageencoding="utf-8">
```

* ColdBox uses the core java resource bundle flavor so you have to use a proper resource bundle tool to manage these.