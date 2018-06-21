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
  * (string) **shipping_price** - formatted price string (**"10,50"**)
  * (float) **shipping_price_value** - float price value (**10.5**)
  * (string) **position_total_price** - formatted price string (**"120,05"**)
  * (float) **position_total_price_value** - float price value (**120.05**)
  * (string) **total_price** - formatted price string (**"130,55"**)
  * (float) **total_price_value** - float price value (**130.55**)
  * (array) **property**
  * (array) **order_position_id**
  * (\October\Rain\Argon\Argon) **created_at**
  * (\October\Rain\Argon\Argon) **updated_at**
  * ([StatusItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/StatusItem)) **status**
  * ([PaymentMethodItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/PaymentMethodItem)) **payment_method**
  * ([ShippingTypeItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/ShippingTypeItem)) **shipping_type**
  * ([OrderPositionCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/OrderPositionCollection)) **order_position**