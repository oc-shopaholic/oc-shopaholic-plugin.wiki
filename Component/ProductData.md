# ProductData component

The component allows to work with [ProductItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/ProductItem) class objects.

The ProductData class is extended from [ElementData](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementData) class.

Usage example:
```twig

{# Get product item with ID = 10 #}
{% set obProduct = ProductData.get(10) %}
{% if obProduct.isNotEmpty() %}
    <div data-id="{{ obProduct.id }}">
        <h1>{{ obProduct.name }}</h1>
        {% if obProduct.preview_image is not empty %}
            <img src="{{ obProduct.preview_image.path }}" title="{{ obProduct.preview_image.title }}" alt="{{ obProduct.preview_image.description }}">
        {% endif %}
        <span>Category: {{ obProduct.category.name }}</span>
        <span>Brand: {{ obProduct.brand.name }}</span>
        <span>Brand: {{ obProduct.brand.name }}</span>
        {% set obOffer = obProduct.offer.first() %}
        {% if obOffer.isNotEmpty()%}  
            <span>Price: {{ obOffer.price }} {{ obOffer.currency }}</span>
        {% endif %}
        <div>{{ obProduct.description|raw }}</div>
    </div>
{% endif %}
```

## Plugin extension "Compare for shopaholic"

**[Compare for Shopaholic](https://github.com/lovata/oc-shopaholic-plugin/wiki/CompareForShopaholic)** plugin adds methods:

### onAddToCompare()

Methods adds product to compare

```javascript
$.request('ProductData::onAddToCompare', {
    data: {'product_id': 10}
});
```

### onRemoveFromCompare()

Methods removes product from compare

```javascript
$.request('ProductData::onRemoveFromCompare', {
    data: {'product_id': 10}
});
```

### onClearCompareList()

Methods clears the list of products added to the compare

```javascript
$.request('ProductData::onClearCompareList');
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