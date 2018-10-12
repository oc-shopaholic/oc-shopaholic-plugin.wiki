# CartPositionItem class

CartPositionItem class is available in **[Orders for Shopaholic](http://octobercms.com/plugin/lovata-ordersshopaholic)** plugin.

The class allows to work with a cached data array of [CartPosition](https://github.com/lovata/oc-shopaholic-plugin/wiki/CartPositionModel) model.

The CartPositionItem class is extended from [ElementItem](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementItem) class.

## Field list
  * (int) **id**
  * (int) **item_id** - related element ID (morphTo relation)
  * (string) **item_type** - related element model class (morphTo relation)
  * (string) **type** - related element type ('offer')
  * (int) **quantity**
  * (string) **price** - formatted price string (**"1 450,95"**)
  * (float) **price_value** - float price value (**1450.95**)
  * (string) **old_price** - formatted price string, without discounts (**"1 650,95"**)
  * (float) **old_price_value** - float price value, without discounts (**1650.95**)
  * (string) **discount_price** - formatted discount price string (**"200,00"**)
  * (float) **discount_price_value** - float discount price value (**200**)
  * ([PriceContainer]((https://github.com/lovata/oc-shopaholic-plugin/wiki/PriceContainer))) **price_data**
  * (string) **currency** - currency value from settings
  * (array) **property**
  * ([OfferItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/OfferItem)) **item**
  * ([OfferItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/OfferItem)) **offer**