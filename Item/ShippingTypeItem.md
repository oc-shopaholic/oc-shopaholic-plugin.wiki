# ShippingTypeItem class

ShippingTypeItem class is available in **[Orders for Shopaholic](http://octobercms.com/plugin/lovata-ordersshopaholic)** plugin.

The class allows to work with a cached data array of [ShippingType](https://github.com/lovata/oc-shopaholic-plugin/wiki/ShippingTypeModel) model.

The ShippingTypeItem class is extended from [ElementItem](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementItem) class.

## Field list
  * (int) **id**
  * (string) **name**
  * (string) **code**
  * (string) **preview_text**
  * (string) **price** - formatted price string (**"5,95"**)
  * (float) **price_value** - float price value (**5.95**)
  * (string) **currency** - currency value from settings