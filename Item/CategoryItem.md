# CategoryItem class

The class allows to work with a cached data array of [Category](https://github.com/lovata/oc-shopaholic-plugin/wiki/CategoryModel) model.

The CategoryItem class is extended from [ElementItem](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementItem) class.

## Field list
  * (int) **id**
  * (string) **name**
  * (string) **slug**
  * (string) **code**
  * (string) **preview_text**
  * \System\Models\File **preview_image**
  * (string) **description**
  * \October\Rain\Database\Collection|\System\Models\File[] **images**
  * (int) **nest_depth**
  * (int) **product_count**
  * (int) **parent_id**
  * [CategoryItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/CategoryItem) **parent** - object of parent category
  * (array) **children_id_list** - array with **active** children category ID list
  * [CategoryCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/CategoryCollection) **children** - collection with **active** children category
  
## Method List:

### getPageUrl($sPageCode)
  * $sPageCode - page file name

The method returns the URL of the page. The method gets a list of the CategoryPage components attached on the page and compiles a list of parameters :slug to generate the URL. The CategoryPage components must be attached on the page so that the child categories are higher than the parent categories.

```twig
title = "Product list"
url = "/catalog/:parent/:slug"
layout = "default"
meta_title = "Product list"
is_hidden = 0

[CategoryPage]
slug = "{{ :slug }}"
slug_required = 1

[CategoryPage ParentCategoryPage]
slug = "{{ :parent }}"
slug_required = 1
```


## Plugin extension "Properties for shopaholic"

**[Properties for Shopaholic](http://octobercms.com/plugin/lovata-propertiesshopaholic)** plugin adds fields:
  * (array) product_property_list - array with relation data
  * (array) offer_property_list - array with relation data
  * ([PropertyCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/PropertyCollection)) product_property
  * ([PropertyCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/PropertyCollection)) offer_property
  
"product_property" and "offer_property" fields in CategoryItem object returns [PropertyCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/PropertyCollection)
object with sorted active properties for this category.

**Example: render of property list for category**
  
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

## Plugin extension "Filter for shopaholic"

**[Filter for Shopaholic](http://octobercms.com/plugin/lovata-filtershopaholic)** plugin adds fields:
  * ([FilterPropertyCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/FilterPropertyCollection)) product_filter_property
  * ([FilterPropertyCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/FilterPropertyCollection)) offer_filter_property
  
"product_filter_property" and "offer_filter_property" fields in CategoryItem object returns [FilterPropertyCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/FilterPropertyCollection)
object with sorted active properties for this category. Property collection object has elements with properties, enabled how filters.
"product_filter_property" and "offer_filter_property" fields helps render filter panel by properties of products or offers.

**Example: render of filter panel for category**
  
```twig
[CategoryPage]
slug = "{{ :slug }}"
==

{# Get category item #}
{% set obCategory = CategoryPage.get() %}
<div data-id="{{ obCategory.id }}">
    <h1>{{ obCategory.name }}</h1>
    {# Get products proeprty list for category, enabled how filters #}
    {% set obPropertyList = obCategory.product_filter_property %}
    {% if obPropertyList.isNotEmpty() == true %}
        {% for obProperty in obPropertyList if obProperty.hasValue() %}
            
            {# Render filter name #}
            <div>{{ obPropertyList.getFilterName(obProperty.id) }}</div>
            
            {# Get filter type #}
            {% set sFilterType = obPropertyList.getFilterType(obProperty.id) %}
            
            {# Get proeprty value list #}
            {% set obPropertyValueList = obProperty.property_value.sort().unique().notEmpty() %}
            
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
    {% endif %}
</div>
```