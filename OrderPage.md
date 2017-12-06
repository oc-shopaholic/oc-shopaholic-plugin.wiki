# OrderPage component

The component allows to display page with data of completed orders.

Usage example:
```twig
[OrderPage]
slug = "{{ :slug }}"
==

{# Get order object #}
{% set obOrder = OrderPage.get() %}
<div data-id="{{ obOrder.id }}">
    <h1>{{ obOrder.number }}</h1>
</div>
```

## Plugin extension "Omnipay for Shopaholic"

[Omnipay for Shopaholic](http://octobercms.com/plugin/lovata-omnipayshopaholic) plugin adds methods:

### getPaymentGateway()

Method returns Omnipay gateway object for order

### sendPaymentGateway()

Method sends payment data to gateway and returns gateway response

```php

return $obGateway->purchase($arGatewayData)->send();
```