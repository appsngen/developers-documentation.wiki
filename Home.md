## About AppsNgen
It is important to mention that AppsNgen is NOT a development framework like AngularJS, Bootstrap, EmberJS or others.  AppsNgen application components work just as well when used within any of the modern front-end JavaScript frameworks.  Our main goal is to facilitate implementation _agility_, _re-use_ and _interoperability_ of an individual application component.  We leave the problem of building an overall application to other open and mature development frameworks that development community likes to use.

## Main Concepts
1. _Widget_. It is piece of self-contained code for displaying a program that is written in HTML5/JavaScript and used for rendering some business data. Widgets are used for _dashboard_ building though it can be used independently.
2. _Datasource_. Simply talking it is HTTP REST endpoint. _Datasource_ can be considered as an object or related set of objects that can be requested and encoded in a standard form and sent from server to client. For example, specific dashboard definition or a set of time series records for a specific instrument can both be data sources.
3. _Dashboard_. Page with specific name that displays a set of loosely connected _widgets_ and ensure their interoperability to enhance widgets’ business value
4. _Application_. A set of _dashboards_ and rules that define navigation from one dashboard to another.
Navigation is based on [[events|Events-and-Business-Context]] mechanism: when widget publishes a specific [[events|Events-and-Business-Context]], then application navigates to another dashboard.