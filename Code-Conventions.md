### Code style
Consistency matters. Piskel is using the following conventions : 
- **indentation** : indent with spaces, 2 spaces per indent
- **case** : variable names are in camelcase, constant names are in uppercase
- **private** : 'private' methods are suffixed with one underscore : `myPublicMethod` and `myPrivateMethod_` 
- **blocks** : curly braces are mandatory around blocks in loops and conditionals

### JSCS 

Code Style is now checked at build time with [JSCS](http://jscs.info/overview.html). JSCS checks code style rules, and will fail the build if they are not respected.

It is executed during the default `grunt` build. 
You can also run it explicitly via `grunt lint` or `grunt jscs:js` (the former also runs jshint and leadingIndent validations).

The code style used inherits from [Google code style](https://github.com/jscs-dev/node-jscs/blob/master/presets/google.json) with a few modifications. See configuration below : 

    options : {
      "preset": "google",
      "maximumLineLength": 120,
      "requireCamelCaseOrUpperCaseIdentifiers": "ignoreProperties",
      "validateQuoteMarks": { "mark": "'", "escape": true },
      "disallowMultipleVarDecl": "exceptUndefined",
      "disallowSpacesInAnonymousFunctionExpression": null
    }

### Size & complexity
The average file size in Piskel is between 80 and 90 lines. Files with more than 300 lines should really be exceptional. 