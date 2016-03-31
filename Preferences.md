### Global Preferences
AppsNgen Global Preferences are settings that affect all widgets an organization embeds into its product. In the visual appearance tab you can easily customizing look and feel parameters to follow corporate branding and styling, and making widgets appear natural within the containing site. In the Format tab you can specify formatting preferences like date, time or numbers format. 

The global preferences mechanism allows an organization to set their preferences once, and have those preferences applied to all the widgets that they integrate.

To adjust global preferences, select [Preferences](https://www.appsngen.com/product/preferences/global-visual-settings) from the main menu of the AppsNgen. Changes are depicted in the widget after clicking Apply button and saved after clicking the Save button.

### Widget preferences
Each widget may have a set of preferences that are specific to that particular widget. Some attributes contained within the preferences are required, such as title by which widget will be known.

Some widgets need to give clients a way of configuring them. For example, a charting widget might require a client to select the default date range or interval which should be used at the start, or a symbology which client uses to specify instruments. The user preferences ( `<UserPref>` ) section in the XML file describes the widget preferences and default parameters. Preferences defined here will override Global Preferences with the same names.
```xml
<Module>
  ...
  <UserPref name="displayVolumeChart"
            display_name="Display Volume Chart"
            datatype="bool"
            required="false"
            default_value="false"
            description="Defines whether to display or not volume chart for the primary
  instrument.">
  </UserPref>
  ...
</Module>
```


**UserPref attributes**

| Attribute| Description   | 
| :------------- |:-------------|
|name|Required name of a user preference. Preference may then be referenced programmatically by its name. If `display_name` is not defined, `name` is displayed to the user during editing. Name must contain only letters, numbers, and underscores (i.e. the regular expression ^[a-zA-Z0-9_]+$). Name must be unique in the scope of the widget. While this value is case-sensitive, it is strongly recommended that case alone is not used to make multiple preferences unique, since doing so would likely lead to confusion that could introduce unintended errors. | 
|display_name| Optional string to display alongside the user preferences in the edit window. Recommended to be unique in widget scope.|  
|datatype|Optional string that indicates the data type of the preference. Can be `string`, `integer`, `float`, `bool`, `enum`, `font_weight`, `font_style`, `text_decoration`, `color`, or `hidden` (which is not displayed). The default is string.|   
|required|Optional boolean argument (true or false) indicating whether this user preference is required. The default is `false`.|   
|default_value|String value that indicates a user preference's default value. Required for the following data types: `string`, `color`, `integer`, `number`, `float`.|
|pref_type|Optional attribute. `pref_type` determines where the preference options will be displayed in AppsNgen while previewing the widget. By default, _UserPrefs_ are displayed in the _Settings_ section. However, they may be displayed in the _Parameters_ section if _pref_type_ is set to `input_parameter`. Possible values of `pref_type` attribute are: `input_parameter` — causes the preference to be displayed in the _Parameters_ section, instead of the _Settings_ section.|
|group_name|Optional attribute used to logically group related references, so they are displayed together.|

User preferences can also be accessed from an widget using the user preferences JavaScript API, and referencing the specific user preference by its name attribute. Note that parameter references are case-sensitive. Conversely, the values used for setting the data type are case-insensitive. If the data type is not set the preference will default to being rendered as a string data type.


**UserPref data types**

| Attribute| Description   | 
| :------------ |:-------------|
|string         |A simple text string, represented by a textbox control.|
|integer        |An integer value, represented by a textbox control.|
|float          |A floating point value, represented by a textbox control.|
|bool           |A Boolean value (`True/False`), represented by a checkbox.|
|enum           |An enumerated list of values, represented by a dropdown list control. Each value in the list is defined by an `EnumValue` element, with a value attribute that is unique to that list, and a `display_value` specifying exactly what would be displayed in the dropdown list. The UserPref element should also specify a `default_value` attribute, which defines the value in the list to display by default.|
|font_weight    |Font weight selection specifying whether the font is bold, which is represented by the button control labeled "B".|
|font_style     |Font style selection specifying whether the font is italic, which is represented by the button control labeled "I".|
|text_decoration|Font decoration selection, which allows text to be underlined, which is represented by the button control labeled "U".|
|color          |Color selection, depicted as a color swatch. Clicking on the color swatch displays a color palette for selecting another color. Alternatively, hexadecimal value of a desired color may be entered directly.|
|hidden         |Hidden preference that is not displayed. Hidden preferences are created so that integrators may programmatically reference and manipulate the exposed preference in JavaScript by referencing the `UserPref` name.|

### Grouping preferences

It is possible to define grouping of the widget preferences that are logically related. If an widget has many preferences, grouping makes them more readable and manageable. Grouping is done by assigning the same group_name attribute value to each parameter in a group (see example below).

**Grouping preference parameters example**
```xml
<Module>
  ...
  <UserPref name="smaColor" display_name="SMA line color"
  datatype="color" default_value="#FF0000" group_name="Colors" />
  <UserPref name="rsiColor" display_name="RSI line color"
  datatype="color" default_value="#006600" group_name="Colors" />
  ...
</Module>
```

Result — preferences are grouped on the preview pane:

![events](https://github.com/appsngen/developers-documentation/blob/master/images/preferences-grouping.png?raw=true)

### Customizing styles for clients. Using preferences in LESS files.
It is recommended to apply consistent look and feel to all the widgets used on the same portal. Consistency makes it easier for an end-user of the portal to locate and recognize information and controls, and it gives the portal more professional and tidy look. In contrast, inconsistent styling may lead to user confusion, and give portal the perception of lower quality.

For example, suppose one widget identifies hyperlinks by coloring them blue and underlining them, but another widget on the same page displays hyperlinks without underline — it will confuse and frustrate users.

AppsNgen Runtime leverages `LESS CSS` (see http://www.lesscss.org) to dynamically process CSS stylesheets based on client preferences.

To use `LESS CSS` in widget, a link to the stylesheet that contains styles in the `LESS CSS` format should be added.
```html
<link rel="stylesheet" type="text/css" href="style.less"/>
```

When linking to a `LESS CSS` stylesheet, the following settings are required:
* Use rel="stylesheet"
* Use type="text/css"
* Your stylesheet should use the ".less" file extension

Inside less file global preferences or widget preferences can be used. Note that widget preferences should be defined at `application.xml`.

According to the less specification all variables used inside less file should be declared before usage. (Note: default values in less file does not affect resulting css):
```less
/***Widget Frame***/
  /***Background***/
  @GLOBAL_APPLICATION_FRAME_BACKGROUND_COLOR : #d2d2d2;
 
  /***User preferences***/
  @firstColor: #ffffff;
  @secondColor: #ffffff;
```

Then these variables can be used throughout the style sheet:

```less
body {
  background: @GLOBAL_APPLICATION_FRAME_BACKGROUND_COLOR;
}
 
.firstRow {
  background: @firstColor;
}
 
.secondRow {
  background: @secondColor;
}
```

### Accessing preferences from JavaScript.
User preferences can also be accessed from an widget using provided JavaScript API, and referencing a specific user preference by its name attribute. Note that name references are case-sensitive.

Assuming the following `application.xml`:
```xml
<Module>
  ...
  <UserPref name="GLOBAL_LANGUAGE_CODE"
            display_name="Language"
            datatype="enum"
            default_value="en"
            required="true"
            pref_type="input_parameter">
    <EnumValue value="en" display_value="English"/>
    <EnumValue value="es" display_value="Spanish"/>
    <EnumValue value="fr" display_value="French"/>
  </UserPref>
  ...
</Module>
```

The following JavaScript code will get a value of a preference by its name:
```javascript
var prefs = appsngen.prefs.get();
var language = prefs.GLOBAL_LANGUAGE_CODE;
```

As far as preferences are strongly typed there is mechanism for preferences validation:
```html
var validationResult = appsngen.prefs.validate();
if (!validationResult.isValid){
  //show validationResult.message
}
```
`validationResult.message` will contain detailed description of type violations.