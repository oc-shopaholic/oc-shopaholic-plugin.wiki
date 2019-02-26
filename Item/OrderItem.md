# OrderItem class

OrderItem class is available in **[Orders for Shopaholic](http://octobercms.com/plugin/lovata-ordersshopaholic)** plugin.

The class allows to work with a cached data array of [Order](https://github.com/lovata/oc-shopaholic-plugin/wiki/OrderModel) model.

The OrderItem class is extended from [ElementItem](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementItem) class.

## Field list
  * (int) **id**
  * (string) **order_number**
  * (string) **secret_key**
  * (int) **user_id**
  * (int) **status_id**
  * (int) **payment_method_id**
  * (int) **shipping_type_id**
  * (string) **currency_symbol**
  * (string) **currency_code**
  * (string) **shipping_price** - formatted shipping price string (**"10,50"**)
  * (float) **shipping_price_value** - float shipping price value (**10.5**)
  * (string) **old_shipping_price** - formatted old shipping price string (**"12,50"**)
  * (float) **old_shipping_price_value** - float old shipping price value (**12.5**)
  * (string) **discount_shipping_price** - formatted shipping discount price string (**"2,00"**)
  * (float) **discount_shipping_price_value** - float shipping discount price value (**2**)
  * ([ItemPriceContainer](https://github.com/lovata/oc-shopaholic-plugin/wiki/ItemPriceContainer)) **shipping_price_data**
  * (string) **position_total_price** - formatted position total price string (**"120,05"**)
  * (float) **position_total_price_value** - float position total price value (**120.05**)
  * (string) **old_position_total_price** - formatted position total old price string (**"125,05"**)
  * (float) **old_position_total_price_value** - float position total old price value (**125.05**)
  * (string) **discount_position_total_price** - formatted position total discount price string (**"5,00"**)
  * (float) **discount_position_total_price_value** - float position total discount price value (**5**)
  * ([TotalPriceContainer](https://github.com/lovata/oc-shopaholic-plugin/wiki/PriceContainer)) **position_total_price_data**
  * (string) **total_price** - formatted order total price string (**"130,55"**)
  * (float) **total_price_value** - float order total price value (**130.55**)
  * (string) **old_total_price** - formatted order total old price string (**"137,55"**)
  * (float) **old_total_price_value** - float order total old price value (**137.55**)
  * (string) **discount_total_price** - formatted order total discount price string (**"7,00"**)
  * (float) **discount_total_price_value** - float order total discount price value (**7**)
  * ([TotalPriceContainer](https://github.com/lovata/oc-shopaholic-plugin/wiki/PriceContainer)) **total_price_data**
  * (array) **property**
  * (array) **order_position_id**
  * (\October\Rain\Argon\Argon) **created_at**
  * (\October\Rain\Argon\Argon) **updated_at**
  * ([StatusItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/StatusItem)) **status**
  * ([PaymentMethodItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/PaymentMethodItem)) **payment_method**
  * ([ShippingTypeItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/ShippingTypeItem)) **shipping_type**
  * ([OrderPositionCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/OrderPositionCollection)) **order_position**