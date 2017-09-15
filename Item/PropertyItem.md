PropertyItem class is available in [Properties for Shopaholic](http://octobercms.com/plugin/lovata-propertiesshopaholic) plugin.
The class allows to work with a cached data array of [Property](https://github.com/lovata/oc-shopaholic-plugin/wiki/PropertyModel) model.
The PropertyItem class is extended from [ElementItem](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementItem) class.

## Field list
  * (int) **id**
  * (string) **name**
  * (string) **slug**
  * (string) **code**
  * (string) **type**
  * (string) **description**
  * (int) **measure_id**
  * [MeasureItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/MeasureItem) **measure**
  * [PropertyValueCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/PropertyValueCollection) **property_value**