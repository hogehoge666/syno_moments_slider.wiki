
importing ES6 modules in a browser environment causes error

In the browser, you need "type="module" in script tag.

```
<script src="./index.js" type="module"></script>
```

You also need .js extension in the import statement.

```
import MyClass from './my-module.js'
```