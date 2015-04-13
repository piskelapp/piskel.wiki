## Prerequisite
To build Piskel, you need to :
- install Node and Grunt.
- clone the repository
- run npm install

You will need to install casperJs in order to run the integration tests

## Build

### default

Use `grunt` to build the application. The outcome of the build will be put into the `/dest` folder. 

### serve

`grunt serve` will : 
- build the application
- start a server on port __9001__ (serving `dest` folder)
- open a browser on `http://localhost:9001/?debug`
- watch for changes, and rebuild the application if needed

### serve-debug

`grunt serve-debug` will : 
- start a server on port __9901__ (serving `/src` folder)
- open a browser on `http://localhost:9901/?debug`

With `?debug`, piskel will use unpackaged and unminified files. 

### test

`grunt test` will : 
- leading indent validation
- perform jshint validation
- execute unit tests
- execute integration tests (casperJS installation required)

## Continuous integration

Travis is setup for running the grunt test task for each pull request on Piskel. 