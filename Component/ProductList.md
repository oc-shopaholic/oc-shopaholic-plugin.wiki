# ProductList component

The component allows to work with [ProductCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/ProductCollection) class objects. Component apply sorting of collection with default value or request value with key **sort**.
You can set default sorting in component settings.

## Method list

### make($arElementIDList = null)
**Example: render of product list**

Get collection of product, apply sorting, filter by flag "active" and category ID.
```twig

{% set obCategory = CategoryPage.get() %}

{% set obProductList = ProductList.make().sort(ProductList.getSorting()).active().category(obCategory.id) %}
{% if obProductList.isNotEmpty() %}
    <div class="product-list-wrapper">
        {% for obProduct in obProductList %}
            <div data-id="{{ obProduct.id }}">
                <h1>{{ obProduct.name }}</h1>
                {% if obProduct.preview_image is not empty %}
                    <img src="{{ obProduct.preview_image.path }}" title="{{ obProduct.preview_image.title }}" alt="{{ obProduct.preview_image.description }}">
                {% endif %}
                <div>{{ obProduct.preview_text }}</div>
            </div>
        {% endfor %}
    </div>
{% endif %}
```

Get collection of products, apply filter by flag "active" and category ID + [Pagination](https://github.com/lovata/oc-toolbox-plugin/wiki/Components#pagination) component.
```twig

{% set obCategory = CategoryPage.get() %}

{# Get product collection #}
{% set obProductList = ProductList.make().sort(ProductList.getSorting()).active().category(obCategory.id) %}

{# Get array with pagination buttons #}
{% set iPage = Pagination.getPageFromRequest() %}
{% set arPaginationList = Pagination.get(iPage, obProductList.count()) %}

{# Apply pagination to product collection and get array with product items #}
{% set arProductList = obProductList.page(iPage, Pagination.getCountPerPage()) %}

{% if arProductList is not empty %}

    {# Render product list #}
    <div class="product-list-wrapper">
        {% for obProduct in obProductList %}
            <div data-id="{{ obProduct.id }}">
                <h1>{{ obProduct.name }}</h1>
                {% if obProduct.preview_image is not empty %}
                    <img src="{{ obProduct.preview_image.path }}" title="{{ obProduct.preview_image.title }}" alt="{{ obProduct.preview_image.description }}">
                {% endif %}
                <div>{{ obProduct.preview_text }}</div>
            </div>
        {% endfor %}
    </div>
    
    {# Render pagination buttons #}
    {% if arPaginationList is not empty %}
        {% for arPagination in arPaginationList %}
            <a href="/{{ arPagination.value }}" class="{{ arPagination.class }}">{{ arPagination.name }}</a>
        {% endfor %}
    {% endif %}
{% endif %}
```

### getSorting()
Get active sorting key value.

### onAjaxRequest()
Empty method for ajax request.

## Plugin extension "Compare for shopaholic"

**[Compare for Shopaholic](https://github.com/lovata/oc-shopaholic-plugin/wiki/CompareForShopaholic)** plugin adds methods:

### onAddToCompare()

Methods adds product to compare

```javascript
$.request('ProductList::onAddToCompare', {
    data: {'product_id': 10}
});
```

### onRemoveFromCompare()

Methods removes product from compare

```javascript
$.request('ProductList::onRemoveFromCompare', {
    data: {'product_id': 10}
});
```

### onClearCompareList()

Methods clears the list of products added to the compare

```javascript
$.request('ProductList::onClearCompareList');
```

## Plugin extension "Viewed products for shopaholic"

**[Viewed products for Shopaholic](http://octobercms.com/plugin/lovata-viewedproductsshopaholic)** plugin adds method:


### onRemoveFromViewedProductList()

Methods removes product from viewed products list

```javascript
$.request('ProductData::onRemoveFromViewedProductList', {
    data: {'product_id': 10}
});
```

### onClearViewedProductList()

Methods clears the list of viewed products

```javascript
$.request('ProductData::onClearViewedProductList');
```

## Plugin extension "Wish list for shopaholic"

**[Wish list for Shopaholic](https://github.com/lovata/oc-shopaholic-plugin/wiki/WishListForShopaholic)** plugin adds methods:

### onAddToWishList()

Methods adds product to wish list

```javascript
$.request('ProductData::onAddToWishList', {
    data: {'product_id': 10}
});
```

### onRemoveFromWishList()

Methods removes product from wish list

```javascript
$.request('ProductData::onRemoveFromWishList', {
    data: {'product_id': 10}
});
```

### onClearWishList()

Methods clears the list of products added to the wish list

```javascript
$.request('ProductData::onClearWishList');
```