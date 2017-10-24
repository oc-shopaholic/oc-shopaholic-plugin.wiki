# CartElementItem class

CartElementItem class is available in **[Orders for Shopaholic](http://octobercms.com/plugin/lovata-ordersshopaholic)** plugin.

The class allows to work with a cached data array of [CartElement](https://github.com/lovata/oc-shopaholic-plugin/wiki/CartElementModel) model.

The CartElementItem class is extended from [ElementItem](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementItem) class.

## Field list
  * (int) **id**
  * (int) **offer_id**
  * (int) **quantity**
  * (string) **price** - formatted price string (**"1 450,95"**)
  * (float) **price_value** - float price value (**1450.95**)
  * (string) **currency** - currency value from settings
  * ([OfferItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/OfferItem)) **offer**