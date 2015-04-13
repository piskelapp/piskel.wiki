## Prerequisite
To build Piskel, you need to :
- install [https://nodejs.org/ node] and grunt-cli `npm install grunt-cli -g`.
- clone the repository https://github.com/juliandescottes/piskel.git
- run `npm install`
- install CasperJS (needed for integration tests)

## Grunt build targets

### default

`grunt` will build piskel into the `/dest` folder at the root of your repository. 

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