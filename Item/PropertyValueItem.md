# PropertyValueItem class

PropertyValueItem class is available in **[Properties for Shopaholic](http://octobercms.com/plugin/lovata-propertiesshopaholic)** plugin.

The class allows to work with a cached data array of [PropertyValue](https://github.com/lovata/oc-shopaholic-plugin/wiki/PropertyValueModel) model.

The PropertyValueItem class is extended from [ElementItem](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementItem) class.

## Field list
  * (int) **id**
  * (string) **value**
  * (string) **slug**
  * (string) **property_id**
  
## Method list

### hasNotEmptyValue()
The method return true, if value is not empty or value == 0, '0'.