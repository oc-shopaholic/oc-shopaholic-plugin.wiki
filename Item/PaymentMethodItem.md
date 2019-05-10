# PaymentMethodItem class

PaymentMethodItem class is available in **[Orders for Shopaholic](http://octobercms.com/plugin/lovata-ordersshopaholic)** plugin.

The class allows to work with a cached data array of [PaymentMethod](https://github.com/lovata/oc-shopaholic-plugin/wiki/PaymentMethodModel) model.

The PaymentMethodItem class is extended from [ElementItem](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementItem) class.

## Field list
  * (int) **id**
  * (string) **name**
  * (string) **code**
  * (string) **preview_text**

### isAvailable($arData = [])

Method returns true, if payment method are approved via restrictions.
```php
    $obPaymentMethodItem->isAvailable(['state' => 'NY']);
```