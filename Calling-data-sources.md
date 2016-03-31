Widgets may receive data from one or more registered in AppsNgen data sources. AppsNgen proxies all requests from the widget to the data source to verify authentication parameters. Communication is based on Asynchronous JavaScript and XML (AJAX) requests to AppsNgen. Data source returns a response in JavaScript Object Notation (JSON) format.

Here is an example of a data source request. Notice that the first parameter – _dataSourceId_ – provides the serviceID of a data service being called:

**Using appsngen.ajax object to call a RESTful service**
```javascript
var request = {
  dataSourceId: "dataSourceVendor.dataSourceId"
  path:"..",
  params:{
    param1 : 1,
    param2 : true,
    param3 : [3.4, 'value']
  }
};
var ajaxCall = appsngen.ajax(request);
ajaxCall.success(function (response, code) {
  //success handler
});
ajaxCall.error(function (error, code) {
  //error handler
});
```

**Request parameters**

| Name  | Description   | 
| :------------- |:-------------|
|dataSourceId| Unique identifier of data source. Required parameter. | 
|path| Part of url path to data source. Depends from data source. Optional parameter.|  
|params |Object that represents key value pairs of url parameters for request that will be sent to data source. Optional parameter.|   
|headers|Object that represents key value pairs of request headers that will be sent to data source. Optional parameter.|   
|method|HTTP method of request. Can be ‘GET’, ‘POST’, etc. Optional parameter. Default value is ‘GET’.|
|body|Request body. Optional parameter.|

**Available methods**

Javascript `appsngen.ajax(...)` call returns you an object associated with the appropriate AJAX request. It has three methods:

`success` - retrieves _Function_ as a parameter. This method is used to register handler for successfully executed request. Passed handler function will be called if response successfully returned from data source. Important note: as far as AppsNgen supports data sources from different vendors and every data source can have its own error format. Such errors should be processed inside ‘success’ handler. For more details see data sources catalog.

`error` - retrieves _Function_ as a parameter. This method is used to register handler for failed request. Passed handler function will be called if some error happened during request process on AppsNgen side.

`abort` - method without parameters. Used to abort current AJAX request. This method will abort only request which is not completed. After this call neither 'success' nor 'error' handlers will be called.

_Note_: if you register handler for completed AJAX request it will be called immediately (success or error, it depends on the request status).


**Chaining**

_Success_ and _error_ methods return object associated with the same AJAX call. It makes registering handlers a little bit simpler:
```javascript
var request = {
   // request parameters
};
// perform ajax call
appsngen.ajax(request)
  .success(function (response, code) {
         //success handler 1
  })
  .error(function (error, code) {
         //error handler 1
  });
```

**Multiple handlers**

If you want to register multiple handlers just call _success_ or _error_ method once per each handler:
```javascript
var request = {
   // request parameters
};
// perform ajax call
appsngen.ajax(request)
   .success(function (response, code) {
          //success handler 1
   })
   .success(function (response, code) {
          //success handler 2
   })
   .success(function (response, code) {
          //success handler 3
   })
   .error(function (error, code) {
          //error handler 1
   })
   .error(function (error, code) {
          //error handler 2
   });
```

**Custom response parsers**

By default response passed to success or error handlers are in the JSON format. To change default behavior you should redefine the _parseResponse_ method in the AJAX call object:
```javascript
var request = {
    dataSourceId: "dataSourceVendor.dataSourceId"
    path:"..",
    params:{
         param1 : 1,
         param2 : true,
         param3 : [3.4, 'value']
    }
};
var ajaxCall = appsngen.ajax(request);
 
ajaxCall.parseResponse = function (response, statusCode) {
    var result;
 
    // parse response
 
    return result;
};
 
ajaxCall.success(function (parsedResponse, code) {
    //success handler
});
 
ajaxCall.error(function (parsedErrorResponse, code) {
    //error handler
});
```

**Changing success/error condition**

By default the condition for calling _succes_s handler is statusCode === 200 else _error_ hadler will be called. To change default behavior you should redefine the _isSuccessful_ method in the AJAX call object:
```javascript
var request = {
    dataSourceId: "dataSourceVendor.dataSourceId"
    path:"..",
    params:{
         param1 : 1,
         param2 : true,
         param3 : [3.4, 'value']
    }
};
var ajaxCall = appsngen.ajax(request);
 
ajaxCall.isSuccessful = function (response, statusCode) {
    var condition;
 
    // ...
 
    return condition;
};
 
ajaxCall.success(function (parsedResponse, code) {
    //success handler
});
 
ajaxCall.error(function (parsedErrorResponse, code) {
    //error handler
});
```

**Ajax call cancellation**

If you want to abort current AJAX request just call _abort_ method on the associated with the request object. Next example shows how to avoid multiple simultaneous requests:
```javascript
var request = {
   dataSourceId: "dataSourceVendor.dataSourceId"
};
 
var pendingAjaxCall = null;
 
// gets actual data
function makeRequest() {
   if (pendingAjaxCall) {
       pendingAjaxCall.abort();
   }
 
   pendingAjaxCall = appsngen.ajax(request)
      .success(function (response, code) {
          //process data
          pendingAjaxCall = null;
      })
      .error(function (error, code) {
          //process error
          pendingAjaxCall = null;
      });
};
```

_Note_: Completed requests cannot be aborted. Calling abort will have no effect.

**Partial errors**

Every successful response can contain partial errors. Below an example of such response. Note `errors` property:
```javascript
{
  "assetName" : null,
  "errors" : [{"code" : 320,
               "correlationId" : -1,
               "id" : "767ba235-8e42-413f-b9e6-fefaaac2ddd0",
               "message":"Unable to find data. "}],
  "lipperId" : null,
  "rank" : null,
  "symbol" : "40108071wewe"
}
```