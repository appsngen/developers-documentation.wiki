### Introduction
AppsNgen widgets can produce and consume events using API that the AppsNgen platform provides. Events are closely related with business context as they form business context of widgets.

Business context of widgets is defined as history of events that occurred within some application (widget, dashboard, app). Widget can read this history of events and prepare to behave specifically before it has been loaded. For example, the widget can display information depending on the events that occurred on this page before.

Events make it possible for a developer to influence the behavior of the application after it has loaded (_Incoming Events_), and allow the application to communicate information back to the website which contains it (_Outgoing Events)_.

Application developers determine which events the application fires and responds to. The AppsNgen platform standardizes a 
number of commonly used events so that all applications can exchange the essential information in a consistent form. In addition to that, developers are free to define their own events, both incoming and outgoing.

The figure below represents events mechanism on the AppsNgen platform:
![events](https://github.com/appsngen/developers-documentation/blob/master/images/Events-and-BusinessContext.png?raw=true).

### Subscribing To and Publishing Events
A developer can define specific events that widget works with in `<Events>` section.
```xml
<Module>
  ...
  <Metadata>
  ...
    <Events>
      <Event>
        <Name>NEWS</Name>
        <Publish/>
      </Event>
      <Event>
        <Name>SINGLE_INSTRUMENT</Name>
        <Publish/>
        <Description>Single Instrument Channel </Description>
        <Title>Single Instrument </Title>
      </Event>
      <Event>
        <Name>MARKET_CHANGE</Name>
        <Subscribe/>
      </Event>
    </Events>
  ...
</Module>
```

The `<Title>` will be shown as event caption on the Events configuration tab of the AppsNgen portal. `<Name>` identifies channel name that will be used for subscription/publication and is case-sensitive. `<Publish />` and `<Subscribe />` are used to set specified event as publication and subscription. The `<Description>` supplied will also be displayed in the UI, offering users of the widget a detailed explanation of the event. It is recommended to give details of the widget behavior in response to the event or cases (including user interactions) when it's published in the description.

![events](https://github.com/appsngen/developers-documentation/blob/master/images/events-at-portal.png?raw=true)

Following code publishes event
```javascript
var data = {
  type: "Ticker",
  value: "MSFT"
};
var channel = "SINGLE_INSTRUMENT";
appsngen.events.publish(channel, data);
```

In order to subscribe to event
```javascript
var channel = "SINGLE_INSTRUMENT";
appsngen.events.subscribe(channel, function(channel, data, senderId) {
  //place event handler text here
});
```

### Channels
In order to ensure consistency across different widgets and to make it easy for developers to manage multiple widgets on the same page, AppsNgen defines a number of standard events, which may be used to communicate essential, most commonly used information. This means that a client widget only has to publish a single event for an instrument change to be sure that all AppsNgen widgets on that page recognize the instrument change and update according to the new context.

Widget developers are free to define their own event types and names, but if there is a standard event that covers the type of notification already, it is highly recommended to use standard event instead of custom ones.

**Channel types**

| Channel Name  | Data Format   | 
| ------------- |:-------------:|
| NEWS                 | `{headline : <headline>, timestamp : <timestamp>, text : <text>}` | 
| SINGLE_INSTRUMENT    | `{type : <symbology>, value : <symbol>}`                          |  
| MULTIPLE_INSTRUMENTS | `{type : <symbology>, value : [<symbol1>, <symbo2>, <symbol3>]}`  |   
| INDEX_SELECTED       | `{ric:<ric>, symbol:<symbol>, name: <name>, country: <country>}`  |   
| MARKET_CHANGE        | `{market : <market>}`                                             |

### Events metadata
A container web site that contains widgets has possibility to get information about events which the widgets publish or subscribe to. Method `appsngen.events.metadata.get` returns metadata like this:
```javascript
{
"fund_ranking" : {
  "topics" : {
    "SINGLE_INSTRUMENT" : { "subscribe" : true }
  }
},
  "market_stats" : {
    "topics" : {
      "NEWS" : { "publish" : true} ,
      "SINGLE_INSTRUMENT" : { "publish" : true },
      "MARKET_CHANGE" : { "subscribe" : true }
    }
  }
}
```

You also can specify the widget id `appsngen.events.metadata.get(‘market_stats’)`:
```javascript
"market_stats" : {
  "topics" : {
    "NEWS" : { "publish" : true} ,
    "SINGLE_INSTRUMENT" : { "publish" : true },
    "MARKET_CHANGE" : { "subscribe" : true }
  }
}
```

Notice that metadata can be available only after an widget is loaded. So if you want to be sure that metadata is ready you have to handle `appsngen.events.metadata.ready` event:
```javascript
appsngen.events.metadata.ready(function (widgetId, metadata) {
  // Handle metadata for widgetId.
});
```

### Business Context
You have access to the last event for each channel via `appsngen.events.getContext()` method. An example of the returned value:
```javascript
[{ channel: "MARKET_CHANGE", data : 0 },
  { channel: "SINGLE_INSTRUMENT", data: { "type" : "RIC", "value" : "600419.SS" }}]
```

In this array events are ordered in a way that latest events are stored at the beginning of the array. Note: event context by `appsngen.events.getContext()` method is accessible only in the container part of the API.

Widgets have ability to obtain current business context at the `appsngen.ready(handler)` handler. An array containing business context is passed to the handler. It there is no events an empty array will be passed. Example:
```javascript
appsngen.ready(function (eventContext) {
    // here widget flow starts
    var i, event;
 
    for (i = 0; i < eventContext.length; i++) {
        event = eventContext[i];
        switch (event.channel) {
            case 'SINGLE_INSTRUMENT':
                // process SINGLE_INSTRUMENT event by accessing event.data property
                break;
            case 'NEWS':
                // process NEWS event by accessing event.data property
                break;
            default:
                break;
        }
    }
});
```