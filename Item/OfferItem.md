# OfferItem class

The class allows to work with a cached data array of [Offer](https://github.com/lovata/oc-shopaholic-plugin/wiki/OfferModel) model.

The OfferItem class is extended from [ElementItem](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementItem) class.

## Field list
  * (int) **id**
  * (bool) **active**
  * (bool) **trashed**
  * (string) **name**
  * (string) **slug**
  * (string) **code**
  * (string) **preview_text**
  * \System\Models\File **preview_image**
  * (string) **description**
  * \October\Rain\Database\Collection|\System\Models\File[] **images**
  * (int) **product_id**
  * ([ProductItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/ProductItem)) **product**
  * Price fields
    * (string) **price** - formatted price string (**"1 200,48"**)
    * (float) **price_value** - float price value (**1200.48**)
    * (string) **tax_price** - formatted tax price string (**"200,08"**)
    * (float) **tax_price_value** - float tax price value (**200.08**)
    * (string) **price_without_tax** - formatted price without tax string (**"1 000,40"**)
    * (float) **price_without_tax_value** - float price without tax value (**1000.4**)
    * (string) **price_with_tax** - formatted price with tax string (**"1 200,48"**)
    * (float) **price_with_tax_value** - float price with tax value (**1200.48**)
  * Old price fields
    * (string) **old_price** - formatted old price string (**"1 680,48"**)
    * (float) **old_price_value** - float old price value (**1680.48**)
    * (string) **tax_old_price** - formatted tax old price string (**"280,08"**)
    * (float) **tax_old_price_value** - float tax old price value (**280.08**)
    * (string) **old_price_without_tax** - formatted old price without tax string (**"1 400,40"**)
    * (float) **old_price_without_tax_value** - float old price without tax value (**1400.4**)
    * (string) **old_price_with_tax** - formatted old price with tax string (**"1 680,48"**)
    * (float) **old_price_with_tax_value** - float old price with tax value (**1680.48**)
  * Discount price fields
    * (string) **discount_price** - formatted discount price string (**"480,00"**)
    * (float) **discount_price_value** - float discount price value (**480**)
    * (string) **tax_discount_price** - formatted tax discount price string (**"180,00"**)
    * (float) **tax_discount_price_value** - float tax discount price value (**180**)
    * (string) **discount_price_without_tax** - formatted discount price without tax string (**"400,00"**)
    * (float) **discount_price_without_tax_value** - float discount price without tax value (**400**)
    * (string) **discount_price_with_tax** - formatted discount price with tax string (**"480,00"**)
    * (float) **discount_price_with_tax_value** - float discount price with tax value (**480**)
  * (string) **currency** - active currency symbol
  * (string) **currency_code** - active currency code
  * (int) **quantity**
  * (float) **tax_percent**
  * ([TaxCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/TaxCollection)|[TaxItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/TaxItem)[]) **tax_list**
  
## Method List:

### isActive()

Method returns true, if offer is active and not deleted (not trashed).  
```php
if ($obOfferItem->isActive()) {
...
}
```

### setActiveCurrency($sActiveCurrencyCode)

Method set active currency by code
```php
echo $obOfferItem->setActiveCurrency('EUR')->price;
```

### getActiveCurrency()

Method returns active currency code
```php
echo $obOfferItem->getActiveCurrency();
```

### setActivePriceType($iPriceTypeID)

Method set active price type by ID
```php
echo $obOfferItem->setActivePriceType(1)->price;
```

### getActivePriceType()

Method returns active price type ID
```php
echo $obOfferItem->getActivePriceType();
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