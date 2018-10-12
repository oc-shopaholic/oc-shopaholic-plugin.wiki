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
  * (string) **price** - formatted price string per unit at the time of purchase (**"10,50"**)
  * (float) **price_value** - float price value per unit at the time of purchase (**10.50**)
  * (string) **old_price** - formatted old price string per unit at the time of purchase (**"12,50"**)
  * (float) **old_price_value** - float old price value per unit at the time of purchase (**12.50**)
  * (string) **total_price** - formatted order total price string (**"25,50"**)
  * (float) **total_price_value** - float order total price value (**25.5**)
  * (string) **old_total_price** - formatted order total old price string, without discounts (**"31,50"**)
  * (float) **old_total_price_value** - float order total old price value, without discounts (**31.5**)
  * (string) **discount_total_price** - formatted order total discount price string (**"5,00"**)
  * (float) **discount_total_price_value** - float order total discount price value (**5**)
  * ([PriceContainer]((https://github.com/lovata/oc-shopaholic-plugin/wiki/PriceContainer))) **price_data**
  * (string) **currency** - currency value from settings
  * (array) **property**
  * (string) **code**
  * ([OrderItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/OrderItem)) **order**
  * ([OfferItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/OfferItem)) **item**
  * ([OfferItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/OfferItem)) **offer**