# ShippingTypeList component

ShippingTypeList component is available in **[Orders for Shopaholic](http://octobercms.com/plugin/lovata-ordersshopaholic)** plugin.

The component allows to work with [ShippingTypeCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/ShippingTypeCollection) class objects.

## Method list

### make($arElementIDList = null)
**Example: render list of shipping types**

Get collection of shipping types, apply sorting + filter by flag "active"
```twig

{% set obShippingTypeList = ShippingTypeList.make().sort().active() %}
{% if obShippingTypeList.isNotEmpty() %}
    <div class="payment-method-list-wrapper">
        {% for obShippingType in obShippingTypeList %}
            <div data-id="{{ obShippingType.id }}">
                <div>{{ obShippingType.name }}</div>
                <div>{{ obShippingType.preview_text }}</div>
            </div>
        {% endfor %}
    </div>
{% endif %}
```