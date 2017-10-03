# PaymentMethodList component

PaymentMethodList component is available in **[Orders for Shopaholic](http://octobercms.com/plugin/lovata-ordersshopaholic)** plugin.

The component allows to work with [PaymentMethodCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/PaymentMethodCollection) class objects.

## Method list

### make($arElementIDList = null)
**Example: render list of payment methods**

Get collection of payment methods, apply sorting + filter by flag "active"
```twig

{% set obPaymentMethodList = PaymentMethodList.make().sort().active() %}
{% if obPaymentMethodList.isNotEmpty() %}
    <div class="payment-method-list-wrapper">
        {% for obPaymentMethod in obPaymentMethodList %}
            <div data-id="{{ obPaymentMethod.id }}">
                <div>{{ obPaymentMethod.name }}</div>
                <div>{{ obPaymentMethod.preview_text }}</div>
            </div>
        {% endfor %}
    </div>
{% endif %}
```