AnimUML can be used on the Web, or with [Node.js](https://nodejs.org/).
This page lists the dependencies for both cases.

## When using AnimUML on the Web

  * most runtime dependencies are placed in the `lib` folder
    * instead of loading them from a [CDN](https://en.wikipedia.org/wiki/Content_delivery_network)
    * so that using a locally deployed AnimUML server does not require internet access
  * JavaScript dependencies are the following:
    * [Pako](https://nodeca.github.io/pako/): `pako.min.js` (or compression-only `pako_deflate.min.js`)
      * compression
        * to generate PlantUML URIs
        * to create tar.gz archives
          * e.g., for the output of the C code generator
      * compression+decompression
        * for experiments with configuration compression/decompression, as memory optimization
    * [PEG.js](https://pegjs.org/): `peg-0.10.0.min.js`
      * to generate parsers from grammars
      * currently used at runtime
        * could be used at build time (see [[To Build or Not To Build]])
          * to optimize loading & execution time
    * [Cassowary/JS](https://github.com/slightlyoff/cassowary.js/): c.js: 
      * For [ATLc](https://zenodo.org/record/5109454) constraints used in diagrams
    * [param.js](https://www.w3.org/TR/SVGParamPrimer/param.js) from [SVG Parameters 1.0, Part 1: Primer](https://www.w3.org/TR/SVGParamPrimer/), with a few changes
    * [`<zero-md>`](https://zerodevx.github.io/zero-md/): zero-md.min.js
      * along with its dependencies: marked.min.js, prism.min.js, and webcomponents-loader.min.js
      * for Markdown-based documents, such as doc.html / doc.md
  * [Docker](https://www.docker.com/) image dependencies are the following:
    * [traefik](https://traefik.io/)
      * to route requests to corresponding services
    * [plantuml](https://plantuml.com/)
      * to generate PlantUML diagrams without overloading the [public server](https://plantuml.com/plantuml)
      * a custom docker image is used to work around issues with the latest official images
    * [nginx](https://www.nginx.com/)
      * to serve static files (e.g., HTML, JavaScript)
    * [spot](https://spot.lre.epita.fr/)
      * to generate state diagrams from LTL expressions

Remark: [docker-compose](https://docs.docker.com/compose/), which depends on [Docker](https://www.docker.com/) is used to deploy AnimUML servers.

## When using AnimUML with Node.js

All JavaScript dependencies used on the Web are also used with Node.js, except `<zero-md>` and its dependencies.

  * it is only used in command-line and/or headless usage scenarios
    * tests
    * exploration
    * command line tools
      * e.g., to automatically extract figures from a model
  * Node.js-specific dependencies are npm-based
    * defined in `package.json`
    * installable with `npm install`
    * for runtime
      * [subtle](https://www.npmjs.com/package/subtle)
        * an implementation of the web browser crypto API for Node.js
        * used to hash configurations
      * [websocket](https://www.npmjs.com/package/websocket)
        * an implementation of the WebSocket browser API for Node.js
        * used to connect to either of
          * remote analysis tools (e.g., [OBP](http://www.obpcdl.org/))
          * remote engines (e.g., the [EMI/UML](http://www.obpcdl.org/bare-metal-uml/) bare-metal UML interpreter)
          * controllable generated C code
    * for development
      * [webpack](https://webpack.js.org/) & [Babel](https://babeljs.io/) modules
        * to build modules (see [[To Build or Not To Build]])
      * [nyc](https://www.npmjs.com/package/nyc), [istanbul](https://www.npmjs.com/package/istanbul) & [mocha](https://www.npmjs.com/package/mocha)
        * for tests (see [[Tests]])
      * [svgdom](https://www.npmjs.com/package/svgdom)
        * used to simulate an SVG context in Node.js
          * so that ATLc-based diagrams can be generated during tests
      * [dotenv](https://www.npmjs.com/package/dotenv)
        * used to configure tests using a local .env file
      * [node-fetch](https://www.npmjs.com/package/node-fetch)
        * an implementation of the web browser fetch API for Node.js
      * [grammkit](https://www.npmjs.com/package/grammkit)
        * PEG.js to railroad diagrams, used to generate diagrams for the documentation
