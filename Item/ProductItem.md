# ProductItem class

The class allows to work with a cached data array of [Product](https://github.com/lovata/oc-shopaholic-plugin/wiki/ProductModel) model.

The ProductItem class is extended from [ElementItem](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementItem) class.

## Field list
  * (int) **id**
  * (string) **name**
  * (string) **slug**
  * (string) **code**
  * (string) **preview_text**
  * \System\Models\File **preview_image**
  * (string) **description**
  * \October\Rain\Database\Collection|\System\Models\File[] **images**
  * (int) **category_id**
  * [CategoryItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/CategoryItem) category
  * (int) **brand_id**
  * [BrandItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/BrandItem) brand
  * (array) **offer_id_list** - **active** offer ID list
  * ([OfferCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/OfferCollection)) **offer** - collection with **active** offers
  
## Plugin extension "Properties for shopaholic"

**[Properties for Shopaholic](http://octobercms.com/plugin/lovata-propertiesshopaholic)** plugin adds fields:
  * ([PropertyCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/PropertyCollection)) property
  
"property" field in ProductItem object returns [PropertyCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/PropertyCollection)
object with sorted active properties for this product.

**Example: render of property list for product**
  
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

## Plugin extension "Reviews for Shopaholic"


**[Reviews for Shopaholic](http://octobercms.com/plugin/lovata-reviewsshopaholic)** plugin adds fields:
  * (float) rating
  * ([ReviewCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/ReviewCollection)) property
  
"property" field in ProductItem object returns [ReviewCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/ReviewCollection)
object with sorted reviews for this product.

**Example: render product reviews on product page**
  
```twig
[ProductPage]
slug = "{{ :slug }}"
==

{# Get product item #}s
{% set obProduct = ProductPage.get() %}
<div data-id="{{ obProduct.id }}">
    <h1>{{ obProduct.name }}</h1>
    <div>{{ obProduct.rating }}</div>
    {# Get list of reviews #}
    {% set obReviewList = obProduct.review %}
    {% if obReviewList.isNotEmpty() == true %}
        <ul>
            {% for obReview in obReviewList %}
            <li>{{ obReview.comment }}</li>
            {% endfor %}
        </ul>
    {% endif %}
</div>
```