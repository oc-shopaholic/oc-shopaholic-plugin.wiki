# OfferItem class

The class allows to work with a cached data array of [Offer](https://github.com/lovata/oc-shopaholic-plugin/wiki/OfferModel) model.

The OfferItem class is extended from [ElementItem](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementItem) class.

## Field list
  * (int) **id**
  * (string) **name**
  * (string) **slug**
  * (string) **code**
  * (string) **preview_text**
  * \System\Models\File **preview_image**
  * (string) **description**
  * \October\Rain\Database\Collection|\System\Models\File[] **images**
  * (int) **product_id**
  * ([ProductItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/ProductItem)) **product**
  * (string) **price** - formatted price string (**"1 450,95"**)
  * (float) **price_value** - float price value (**1450.95**)
  * (string) **old_price** - formatted old price string (**"1 710,65"**)
  * (float) **old_price_value** - float old price value (**1710.65**)
  * (string) **currency** - currency value from settings
  * (int) **quantity**
  
## Method List:

### isActive()

Method returns true, if offer is active and not deleted (not trashed).  
```php
if ($obOfferItem->isActive()) {
...
}
```

## Plugin extension "Properties for shopaholic"

**[Properties for Shopaholic](http://octobercms.com/plugin/lovata-propertiesshopaholic)** plugin adds fields:
  * ([PropertyCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/PropertyCollection)) property
  
"property" field in OfferItem object returns [PropertyCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/PropertyCollection)
object with sorted active properties for this offer.

**Example: render of property list for offer**
  
```twig
[ProductPage]
slug = "{{ :slug }}"
==

{# Get product item #}
{% set obProduct = ProductPage.get() %}
<div data-id="{{ obProduct.id }}">
    <h1>{{ obProduct.name }}</h1>
    {# Get first offer #}
    {% set obOffer = obProduct.offer.first() %}
    {# Get list of proeprties for offer #}
    {% set obPropertyList = obOffer.property %}
    {% if obPropertyList.isNotEmpty() == true %}
        <ul>
            {% for obProperty in obPropertyList if obProperty.hasValue() %}
                <li>{{ obProperty.name }}: {{ obProperty.property_value.getValueString() }}</li>
            {% endfor %}
        </ul>
    {% endif %}
</div>
```

## Plugin extension "Discounts for shopaholic"

**[Discounts for Shopaholic](http://octobercms.com/plugin/lovata-discountsshopaholic)** plugin adds fields:
  * (string) discount_price
  * (float) discount_price_value
  * (int) discount_id
  * ([DiscountItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/DiscountItem)) discount
  * (float) discount_value
  * (string) discount_type - Available values: fixed, percent.