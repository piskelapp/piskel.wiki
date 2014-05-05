## Prerequisite
To build Piskel, you need to :
- install Node and Grunt.
- clone the repository
- run npm install

## Build

### default

Use `grunt` to build the application. The outcome of the build will be put into the `/dest` folder. 

### server

Use `grunt server` to build the application, start a server and open your default browser on the homepage.

### server:watch

`grunt server:watch` does the same as `grunt server` and also rebuilds the application when the source is modified.

### server:debug

`grunt server:debug` starts a webserver on the `/src` folder, and opens the application in debug mode (appending _?debug_ to the url). 

### test

Use `grunt test` to run jshint validation, closure compilation and integration tests.