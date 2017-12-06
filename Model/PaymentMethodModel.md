# PaymentMethod model

PaymentMethod model is available in **[Orders for Shopaholic](http://octobercms.com/plugin/lovata-ordersshopaholic)** plugin.

PaymentMethod model has **relation** with [Order](https://github.com/lovata/oc-shopaholic-plugin/wiki/OrderModel) model.

**[PaymentMethodItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/PaymentMethodItem)** class allows to work with a cached data array of PaymentMethod model.

**[PaymentMethodCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/PaymentMethodCollection)** class allows to work with a cached list of payment methods.

## Plugin extension "Omnipay for Shopaholic"

[Omnipay for Shopaholic](http://octobercms.com/plugin/lovata-omnipayshopaholic) plugin adds fields **'gateway_id', 'gateway_currency', 'gateway_property', 'before_status_id', 'after_status_id'** to PaymentMethod model.