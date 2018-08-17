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


## Adding meta tags
* Add the values for the meta tag using json in router/index.js
```javascript
export default new Router({
    routes: [
        {
            path: '/',
            name: 'Home',
            component: Home,
            meta: {title: 'Home', description: 'You are on the home page.'}            
        },
        {
            path: '/about',
            name: 'About',
            component: About,
            meta: {title: 'About', description: 'So you want to know about us.'}
        }
    ],
    mode: 'history'
});
```

* Utilize the beforeEach router guard found within main.js to set the attribute
```javascript
router.beforeEach((to, from, next) => {
  document.title = to.meta.title;
  document.querySelector('meta[name="description"]').setAttribute("content", to.meta.description);
  next();
});
```
