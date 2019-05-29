# FilterPanel component

FilterPanel component is available in **[Filter for Shopaholic](https://github.com/lovata/oc-shopaholic-plugin/wiki/FilterForShopaholic)** plugin.

Component allows you to render of custom filter panel for different site pages. For example: search results page, brand page with product list, etc.

## Method list

### getProductPropertyList($arPropertySetList, $obProductList = null, $obOfferList)
  * (array|string) $arPropertySetList - array with list of property set codes
  * ([ProductCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/ProductCollection)) $obProductList - product collection. List of property values will be obtained for this product list.
  * ([OfferCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/OfferCollection)) $obOfferList - offer collection. List of property values will be obtained for this offer list.

**Example: render of filter panel for product property set with code "main"**
  
```twig
[FilterPanel]

[ProductList]
==

{# Get product list collection #}
{% set obProductList = ProductList.make().active() %}

{# Get products proeprty list for property sets with code 'main', enabled how filters #}
{% set obPropertyList = FilterPanel.getProductPropertyList(['main'], obProductList) %}

{% for obProperty in obPropertyList if obProperty.hasValue() %}
    
    {# Render filter name #}
    <div>{{ obProperty.filter_name }}</div>
    
    {# Get filter type #}
    {% set sFilterType = obProperty.filter_type %}
    
    {# Get proeprty value list #}
    {% set obPropertyValueList = obProperty.property_value.sort() %}
    
    {# Render filtre with type == checkbox #}
    {% if sFilterType == 'checkbox' %}
        {% for obValue in obPropertyValueList %}
            <input type="checkbox" value="{{ obValue.slug }}">
            <label>{{ obValue.value }}</label>
        {% endfor%}
    {% endif %}
    
    {# Render filtre with type == select #}
    {% if sFilterType == 'select' %}
        <select>
            {% for obValue in obPropertyValueList %}
                <option value="{{ obValue.slug }}">{{ obValue.value }}</option>
            {% endfor%}
        </select>
    {% endif %}
{% endfor %}
```

### getOfferPropertyList($arPropertySetList, $obProductList = null, $obOfferList = null)
  * (array|string) $arPropertySetList - array with list of property set codes
  * ([ProductCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/ProductCollection)) $obProductList - product collection. List of property values will be obtained for this product list.
  * ([OfferCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/OfferCollection)) $obOfferList - offer collection. List of property values will be obtained for this offer list.

**Example: render of filter panel for offer property set with code "main"**
  
```twig
[FilterPanel]

[ProductList]
==

{# Get product list collection#}
{% set obProductList = ProductList.make().active() %}

{# Get products proeprty list for property sets with code 'main', enabled how filters #}
{% set obPropertyList = FilterPanel.getOfferPropertyList(['main'], obProductList) %}

{% for obProperty in obPropertyList if obProperty.hasValue() %}
    
    {# Render filter name #}
    <div>{{ obProperty.filter_name }}</div>
    
    {# Get filter type #}
    {% set sFilterType = obProperty.filter_type %}
    
    {# Get proeprty value list #}
    {% set obPropertyValueList = obProperty.property_value.sort() %}
    
    {# Render filtre with type == checkbox #}
    {% if sFilterType == 'checkbox' %}
        {% for obValue in obPropertyValueList %}
            <input type="checkbox" value="{{ obValue.slug }}">
            <label>{{ obValue.value }}</label>
        {% endfor%}
    {% endif %}
    
    {# Render filtre with type == select #}
    {% if sFilterType == 'select' %}
        <select>
            {% for obValue in obPropertyValueList %}
                <option value="{{ obValue.slug }}">{{ obValue.value }}</option>
            {% endfor%}
        </select>
    {% endif %}
{% endfor %}
```