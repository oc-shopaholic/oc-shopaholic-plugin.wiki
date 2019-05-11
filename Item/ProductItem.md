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
  * (array) **additional_category_id**
  * ([CategoryCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/CategoryCollection)) **additional_category** - collection of additional categories
  
## Method List:

### isActive()

Method returns true, if offer is active and not deleted (not trashed).  
```php
if ($obProductItem->isActive()) {
...
}
```

### getPageUrl($sPageCode = 'product')
  * $sPageCode - page file name

The method returns the URL of the page. The method gets a list of the ProductPage, BrandPage, CategoryPage components attached on the page and compiles a list of parameters :slug to generate the URL.
The CategoryPage components must be attached on the page so that the child categories are higher than the parent categories.

```twig
title = "Product page"
url = "/catalog/:main_category/:category/:brand/:slug"
layout = "default"
meta_title = "Product page"
is_hidden = 0

[ProductPage]
slug = "{{ :slug }}"
slug_required = 1

[BrandPage]
slug = "{{ :brand }}"
slug_required = 1

[CategoryPage]
slug = "{{ :category }}"
slug_required = 1

[CategoryPage ParentCategoryPage]
slug = "{{ :main_category }}"
slug_required = 1
```
  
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
  * (float) **rating**
  * (array) **rating_data** For example: [1 => 0, 2 => 4, 3 => 7, 4 => 21, 5 => 48]
  * ([ReviewCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/ReviewCollection)) **review**
  
"review" field in ProductItem object returns [ReviewCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/ReviewCollection)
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

**[Reviews for Shopaholic](http://octobercms.com/plugin/lovata-reviewsshopaholic)** plugin adds methods (For example rating_data = [1 => 0, 2 => 0, 3 => 0, 4 => 3, 5 => 1]):

  * **getRatingCount($iRating)** - Method returns the number of reviews with a rating value = $iRating. For example: $obProduct->getRatingCount(4) returns 3.
  * **getRatingPercent($iRating)** - Method returns the number of reviews with a rating value = $iRating in percentage. For example: $obProduct->getRatingPercent(4) returns 75.
  * **getRatingTotalCount()** - Method returns total count of reviews with a rating. For example: $obProduct->getRatingTotalCount() returns 4.

## Plugin extension "Related products for Shopaholic"

**[Related products for Shopaholic](http://octobercms.com/plugin/lovata-relatedproductsshopaholic)** plugin adds fields:
  * ([ProductCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/ProductCollection)) **related**
  
"related" field in ProductItem object returns [ProductCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/ProductCollection)
object with related products.

**Example: render product list of related products on product page**

```twig
[ProductPage]
slug = "{{ :slug }}"
==

{# Get product item #}s
{% set obProduct = ProductPage.get() %}
<div data-id="{{ obProduct.id }}">
    <h1>{{ obProduct.name }}</h1>
    
    {# Get list of related products #}
    {% set obProductList = obProduct.related.active() %}
    {% if obProductList.isNotEmpty() == true %}
        <ul>
            {% for obRelatedProduct in obProductList %}
                <li>{{ obRelatedProduct.name }}</li>
            {% endfor %}
        </ul>
    {% endif %}
</div>
```

## Plugin extension "Accessories for Shopaholic"

**[Accessories for Shopaholic](http://octobercms.com/plugin/lovata-accessoriesshopaholic)** plugin adds fields:
  * ([ProductCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/ProductCollection)) **accessory**
  
"accessory" field in ProductItem object returns [ProductCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/ProductCollection)
object with accessories of the product.

**Example: render product list of accessories on product page**

```twig
[ProductPage]
slug = "{{ :slug }}"
==

{# Get product item #}s
{% set obProduct = ProductPage.get() %}
<div data-id="{{ obProduct.id }}">
    <h1>{{ obProduct.name }}</h1>
    
    {# Get list of accessory #}
    {% set obProductList = obProduct.accessory.active() %}
    {% if obProductList.isNotEmpty() == true %}
        <ul>
            {% for obAccessoryProduct in obProductList %}
                <li>{{ obAccessoryProduct.name }}</li>
            {% endfor %}
        </ul>
    {% endif %}
</div>
```

## Plugin extension "Compare for shopaholic"

**[Compare for Shopaholic](https://github.com/lovata/oc-shopaholic-plugin/wiki/CompareForShopaholic)** plugin adds method:

### inCompare()

Method returns true if the product is added in compare.
```twig
[ProductPage]
slug = "{{ :slug }}"
==

{# Get product item #}
{% set obProduct = ProductPage.get() %}
{% if obProduct.inCompare() %}
    <div>in compare</div>
{% endif %}
```

## Plugin extension "Wish list for shopaholic"

**[Wish list for Shopaholic](https://github.com/lovata/oc-shopaholic-plugin/wiki/WishListForShopaholic)** plugin adds method:

### inWishList()

Method returns true if the product is added in wish list.
```twig
[ProductPage]
slug = "{{ :slug }}"
==

{# Get product item #}
{% set obProduct = ProductPage.get() %}
{% if obProduct.inWishList() %}
    <div>in wish list</div>
{% endif %}
```

## Plugin extension "Labels for Shopaholic"

**[Labels for Shopaholic](http://octobercms.com/plugin/lovata-labelsshopaholic)** plugin adds fields:
  * ([LabelCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/LabelCollection)) **label**
  
"label" field in ProductItem object returns [LabelCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/LabelCollection)
object with labels of the product.

**Example: render label list on product page**

```twig
[ProductPage]
slug = "{{ :slug }}"
==

{# Get product item #}s
{% set obProduct = ProductPage.get() %}
<div data-id="{{ obProduct.id }}">
    <h1>{{ obProduct.name }}</h1>
    
    {# Get list of labels #}
    {% set obLabelList = obProduct.label.active().sort() %}
    {% if obLabelList.isNotEmpty() == true %}
        <ul>
            {% for obLabel in obLabelList %}
                <li>{{ obLabel.name }}</li>
            {% endfor %}
        </ul>
    {% endif %}
</div>
```