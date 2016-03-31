After your widget was deployed to the AppsNgen infrastructure all relative source URLs in your widget are changed to work via the AppsNgen container. The `appsngen.resourceUrl` property is string value with a part of new resource URL that actually gives you possibility to load a resource dynamically in your widget. Here is an example of code that uses RequireJS and shows how to use the `appsngen.resourceUrl` property.

First of all you need to initialize RequireJS with new `baseUrl`. It should be done at `appsngen.ready` event.
```javascript
appsngen.ready(function() {
    // Config requirejs
    require.config({
        baseUrl: appsngen.resourceUrl
    });

    // Load main script.
    require(['scripts/app']);
});
```

After that you can load your modules using RequireJS as you do it usually.
```javascript
// Here we can place some base app logic
console.log('main script');

// and load other modules from the app folder.
require(["scripts/app.util"], function (util) {
    console.log('the ulils module loaded:', util);
});
```