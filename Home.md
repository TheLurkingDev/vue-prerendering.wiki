## Running locally
* Build the application
  * `npm run build`
* Change the directory to `dist`
  * `cd dist`
* Run using http-server
  * `http-server`



## Pre-rendering routes
* Edit webpack.config.js to add routes to be pre-rendered
```javascript
new PrerenderSpaPlugin(
      // Absolute path to compiled SPA
      path.resolve(__dirname, './dist'),
      // List of routes to prerender
      [ '/', '/about' ],
      {
        // Options 
      }
    ),
```


