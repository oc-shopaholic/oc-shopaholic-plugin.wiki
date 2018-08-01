# Integration with custom payment gateway

Required steps that you need to perform to successfully integrate with your custom payment gateway:
* Extend PaymentMethod model form. Add payment gateway properties.
* Add your payment gateway to list of available payment gateways in the PaymentMethod model form. Use **shopaholic.payment_method.get.gateway.list** event.
```php
    Event::listen(\Lovata\OrdersShopaholic\Models\PaymentMethod::EVENT_GET_GATEWAY_LIST, function() {
        $arPaymentMethodList = [
            'paypal_express' => 'Paypal express',
            'paypal_pro'     => 'PaypalPro',
        ];
        
        return $arPaymentMethodList;
    });
```
* Add your PaymentGateway class. PaymentGateway class should
extend of [AbstractPaymentGateway](https://github.com/lovata/oc-shopaholic-plugin/wiki/AbstractPaymentGateway) abstract class
or implement of [PaymentGatewayInterface](https://github.com/lovata/oc-shopaholic-plugin/wiki/PaymentGatewayInterface) interface.
* Extend PaymentMethod model. Add payment gateway class.
```php
    PaymentGateway:extend(function ($obElement) {
        /** @var PaymentMethod $obElement */
        
        $obElement->addGatewayClass('my_custom_payment', PaymentGateway::class);
    }
```