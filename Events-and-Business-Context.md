AppsNgen widgets can produce and consume events using API that the AppsNgen platform provides. Events are closely related with business context as they form business context of widgets.

Business context of widgets is defined as history of events that occurred within some application (widget, dashboard, app). Widget can read this history of events and prepare to behave specifically before it has been loaded. For example, the widget can display information depending on the events that occurred on this page before.

Events make it possible for a developer to influence the behavior of the application after it has loaded (_Incoming Events_), and allow the application to communicate information back to the website which contains it (_Outgoing Events)_.

Application developers determine which events the application fires and responds to. The AppsNgen platform standardizes a 
number of commonly used events so that all applications can exchange the essential information in a consistent form. In addition to that, developers are free to define their own events, both incoming and outgoing.

The figure below represents events mechanism on the AppsNgen platform:
![events](https://github.com/appsngen/developers-documentation/blob/master/images/Events-and-BusinessContext.png?raw=true).