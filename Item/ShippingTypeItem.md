# ShippingTypeItem class

ShippingTypeItem class is available in **[Orders for Shopaholic](http://octobercms.com/plugin/lovata-ordersshopaholic)** plugin.

The class allows to work with a cached data array of [ShippingType](https://github.com/lovata/oc-shopaholic-plugin/wiki/ShippingTypeModel) model.

The ShippingTypeItem class is extended from [ElementItem](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementItem) class.

## Field list
  * (int) **id**
  * (string) **name**
  * (string) **code**
  * (string) **preview_text**
  * (string) **price** - formatted price string (**"5,50"**)
  * (float) **price_value** - float price value (**5.5**)
  * (string) **old_price** - formatted price string, without discounts (**"7,50"**)
  * (float) **old_price_value** - float price value, without discounts (**7.5**)
  * (string) **discount_price** - formatted discount price string (**"2,00"**)
  * (float) **discount_price_value** - float discount price value (**2**)
  * ([PriceContainer]((https://github.com/lovata/oc-shopaholic-plugin/wiki/PriceContainer))) **price_data**
  * (string) **currency** - currency value from settings