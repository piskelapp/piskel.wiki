## Prerequisite
To build Piskel, you need to :
- install Node and Grunt.
- clone the repository
- run npm install

You will need to install casperJs in order to run the integration tests

## Build

### default

Use `grunt` to build the application. The outcome of the build will be put into the `/dest` folder. 

### server

Use `grunt server` to build the application, start a server and open your default browser on the homepage. Easiest way to launch the application locally to quickly try out a local install.

### server:watch

`grunt server:watch` does the same as `grunt server` and also rebuilds the application on the fly when the source is modified.

### server:debug

`grunt server:debug` starts a webserver on the `/src` folder, and opens the application in debug mode (appending _?debug_ to the url). 

The application will use unpackaged and unminified files read directly from the source folder. 

### test

Use `grunt test` to run jshint validation, closure compilation and integration tests. You will need casperJs to run the integration tests.

## Continuous integration

Travis is setup for running the grunt test task for each pull request on Piskel. 