The class allows to work with a list of products.
The ProductCollection class is derived from [ElementCollection](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementCollection).
The ProductCollection class returns arrays of  [ProductItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/ProductItem) class objects.

## Method List:
### sort($sSorting)

Method sorts the elements of a collection by $sSorting value.
Available sorting value: 'no', 'price|asc', 'price|desc', 'new', 'popularity|desc' (Work with "Popularity for Shopaholic" plugin).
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

Метод возвращает объект класса [OfferItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/OfferItem) c минимальной/максимальной
ценой среди товаров коллекции.
```php
    $obList = ProductCollection::make()->active()->category(2);
    $obOfferMinPrice = $obList->getOfferMinPrice();
    $obOfferMaxPrice = $obList->getOfferMaxPrice();
```