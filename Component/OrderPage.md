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
    <h1>{{ obOrder.order_number }}</h1>
</div>
```

### onPurchase()

Method adds ability to send purchase request to payment gateway from order page.