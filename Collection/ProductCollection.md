# ProductCollection class

The class allows to work with a cached list of products.

The ProductCollection class is extended from [ElementCollection](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementCollection) class.

The ProductCollection class returns arrays of  [ProductItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/ProductItem) class objects.

## Method List:
### sort($sSorting)

Method sorts the elements of a collection by $sSorting value.
Available sorting value:
  * 'no' - default value
  * 'price|asc'
  * 'price|desc'
  * 'new'
  * 'popularity|desc' (Available with "Popularity for Shopaholic" plugin).
```php
    $obList = ProductCollection::make([1,2,10,15])->sort('price|desc');
```

### active()

Method applies a filter to the field "active" = true  for the elements of a collection
```php
    $obList = ProductCollection::make([1,2,10,15])->active();
```

### category($iCategoryID)
  * $iCategoryID - product category ID

Method applies a filter by the category ID.
```php
    $obList = ProductCollection::make()->category(2);
```

### brand($iBrandID)
  * $iBrandID - product brand ID

Method applies a filter by the brand ID.
```php
    $obList = ProductCollection::make()->brand(2);
```

### getOfferMinPrice()/getOfferMaxPrice()

Method returns object of [OfferItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/OfferItem) class with min/max price value
for product collection. Method returns only active offer.

```php
    $obList = ProductCollection::make()->active()->category(2);
    $obOfferMinPrice = $obList->getOfferMinPrice();
    $obOfferMaxPrice = $obList->getOfferMaxPrice();
```