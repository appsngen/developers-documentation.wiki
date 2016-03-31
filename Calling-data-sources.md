Widgets may receive data from one or more registered in AppsNgen data sources. AppsNgen proxies all requests from the widget to the data source to verify authentication parameters. Communication is based on Asynchronous JavaScript and XML (AJAX) requests to AppsNgen. Data source returns a response in JavaScript Object Notation (JSON) format.

Here is an example of a data source request. Notice that the first parameter – dataSourceId – provides the serviceID of a data service being called:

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