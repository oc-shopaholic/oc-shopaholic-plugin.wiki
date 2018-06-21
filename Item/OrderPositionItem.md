# OrderPositionItem class

OrderPositionItem class is available in **[Orders for Shopaholic](http://octobercms.com/plugin/lovata-ordersshopaholic)** plugin.

The class allows to work with a cached data array of [OrderPosition](https://github.com/lovata/oc-shopaholic-plugin/wiki/OrderPositionModel) model.

The OrderPositionItem class is extended from [ElementItem](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementItem) class.

## Field list
  * (int) **id**
  * (int) **order_id**
  * (int) **item_id** - related element ID (morphTo relation)
  * (string) **item_type** - related element model class (morphTo relation)
  * (string) **type** - related element type ('offer')
  * (int) **quantity**
  * (string) **price** - formatted price string (**"10,05"**)
  * (float) **price_value** - float price value (**10.05**)
  * (string) **old_price** - formatted price string (**"10,55"**)
  * (float) **old_price_value** - float price value (**10.55**)
  * (string) **total_price** - formatted price string (**"20,1"**)
  * (float) **total_price_value** - float price value (**20.1**)
  * (string) **currency** - currency value from settings
  * (array) **property**
  * (string) **code**
  * ([OrderItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/OrderItem)) **order**
  * ([OfferItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/OfferItem)) **item**
  * ([OfferItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/OfferItem)) **offer**