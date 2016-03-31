### Formatting prefrences
Significant part of the Global Preferences is Format tab. This tab contains preferences that affect `symbol`, `number`, `date` and `time` format and also here is default language defined. 

_Important note_: this preferences can affect all data listed above only if widget developer has implemented formatting properly.

Here are the whole list of format preferences:

| Preference name| Description   | 
| :------------- |:-------------|
|GLOBAL_PREFERRED_SYMBOLOGY|You should use the preferred symbology param in your widget if you work with different symbologies.|
|GLOBAL_PREFERRED_COUNTRY  |You should use the preferred country param for symbologies that requires specifying country for resolving.|
|GLOBAL_LANGUAGE_CODE      |Language code.|
|GLOBAL_DATE_FORMAT_MASK   |Mask that allows you to format date values.|
|GLOBAL_TIME_FORMAT_MASK   |Mask that allows you to format time values.|
|GLOBAL_TIME_ZONE          |Allows you to specify time zone offset in minutes for your datetime value.|
|GLOBAL_CONVERT_TIME_FORMAT|Shows whether you should convert time zone.|
|GLOBAL_DISPLAY_TIME_ZONE  |A mask for time zone value.|
|GLOBAL_NUMBER_FORMAT_GENERAL_DECIMAL_PLACES     |Count of decimal places for numbers.|
|GLOBAL_NUMBER_FORMAT_LARGE_NUMBER_DECIMAL_PLACES|Count of decimal places for large numbers.|
|GLOBAL_NUMBER_FORMAT_SMALL_NUMBER_DECIMAL_PLACES|Count of decimal places for small numbers.|
|GLOBAL_NUMBER_FORMAT_PERCENTAGE_DECIMAL_PLACES  |Count of decimal places for percent values.|
|GLOBAL_NUMBER_FORMAT_RATIO_DECIMAL_PLACES       |Count of decimal places for ratio values.|
|GLOBAL_NUMBER_FORMAT_CURRENCY_DECIMAL_PLACES    |Count of decimal places for currency values.|
|GLOBAL_NUMBER_FORMAT_DECIMAL_SEPARATOR          |Number decimal separator.|
|GLOBAL_NUMBER_FORMAT_GROUP_SEPARATOR            |Number group separator.|
|GLOBAL_NUMBER_FORMAT_NEGATIVE                   |Negative number format.|

### Formatter API