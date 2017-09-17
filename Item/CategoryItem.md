# CategoryItem class

The class allows to work with a cached data array of [Category](https://github.com/lovata/oc-shopaholic-plugin/wiki/CategoryModel) model.

The CategoryItem class is extended from [ElementItem](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementItem) class.

## Field list
  * (int) **id**
  * (string) **name**
  * (string) **slug**
  * (string) **code**
  * (string) **preview_text**
  * (array) **preview_image** - array with file data ([see](https://github.com/kharanenka/oc-data-file-model)).
  * (string) **description**
  * (array) **images** - array with file list ([see](https://github.com/kharanenka/oc-data-file-model)).
  * (int) **nest_depth**
  * (int) **product_count**
  * (int) **parent_id**
  * [CategoryItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/CategoryItem) **parent** - object of parent category
  * (array) **children_id_list** - array with **active** children category ID list
  * [CategoryCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/CategoryCollection) **children** - collection with **active** children category
  
## Plugin extension "Properties for shopaholic"

**[Properties for Shopaholic](http://octobercms.com/plugin/lovata-propertiesshopaholic)** plugin adds fields:
  * (array) product_property_list - array with relation data
  * (array) offer_property_list - array with relation data
  * ([PropertyCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/PropertyCollection)) product_property
  * ([PropertyCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/PropertyCollection)) offer_property
  
"product_property" and "offer_property" fields in CategoryItem object returns [PropertyCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/PropertyCollection)
object with sorted active properties for this category.

**Example**
  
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
    {% if obPropertyList.isNotEmpty == true %}
        <ul>
            {% for obProeprty in obPropertyList if obProeprty.hasValue() %}
                <li>{{ obProeprty.name }}</li>
            {% endif%}
        </ul>
    {% endif %}
</div>
```