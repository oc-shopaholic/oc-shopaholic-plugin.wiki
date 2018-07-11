# PropertyItem class

PropertyItem class is available in **[Properties for Shopaholic](http://octobercms.com/plugin/lovata-propertiesshopaholic)** plugin.

The class allows to work with a cached data array of [Property](https://github.com/lovata/oc-shopaholic-plugin/wiki/PropertyModel) model.

The PropertyItem class is extended from [ElementItem](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementItem) class.

## Field list
  * (int) **id**
  * (string) **name**
  * (string) **slug**
  * (string) **code**
  * (string) **type**
  * (string) **description**
  * (int) **measure_id**
  * [MeasureItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/MeasureItem) **measure**
  * [PropertyValueCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/PropertyValueCollection) **property_value**
  * (string) **filter_type**
  * (string) **filter_name**
  
## Method list

### hasValue()
Return true, if property has not empty value.

**Example:  render of property list**
  1. Render category property list.
  
```twig
[CategoryPage]
slug = "{{ :slug }}"
==

{# Get category item #}
{% set obCategory = CategoryPage.get() %}
<div data-id="{{ obCategory.id }}">
    <h1>{{ obCategory.name }}</h1>
    {# Get products proeprty list for category #}
    {% set obPropertyList = obCategory.product_property %}
    {% if obPropertyList.isNotEmpty() == true %}
        <ul>
            {% for obProperty in obPropertyList if obProperty.hasValue() %}
                <li>{{ obProperty.name }}: {{ obProperty.property_value.getValueString() }}</li>
            {% endfor %}
        </ul>
    {% endif %}
</div>
```

  2. Render product property list.
  
```twig
[ProductPage]
slug = "{{ :slug }}"
==

{# Get product item #}
{% set obProduct = ProductPage.get() %}
<div data-id="{{ obProduct.id }}">
    <h1>{{ obProduct.name }}</h1>
    {# Get list of proeprties for product #}
    {% set obPropertyList = obProduct.property %}
    {% if obPropertyList.isNotEmpty() == true %}
        <ul>
            {% for obProperty in obPropertyList if obProperty.hasValue() %}
                <li>{{ obProperty.name }}: {{ obProperty.property_value.getValueString() }}</li>
            {% endfor %}
        </ul>
    {% endif %}
</div>
```