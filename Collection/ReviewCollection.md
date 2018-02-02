# ReviewCollection class

The class allows to work with a cached list of reviews.

ReviewCollection class is available in **[Reviews for Shopaholic](http://octobercms.com/plugin/lovata-reviewsshopaholic)** plugin.

The ReviewCollection class is extended from [ElementCollection](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementCollection) class.

The ReviewCollection class returns arrays of  [ReviewItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/ReviewItem) class objects.

## Method List:
### sort()

Method sorts the elements of a collection by the "id" field (desc).
```php
    $obList = ReviewCollection::make()->sort();
```

### active()

Method applies a filter to the field "active" = true  for the elements of a collection.
```php
    $obList = ReviewCollection::make([1,2,10,15])->active();
```

### product($iProductID)
  * $iProductID - product ID

Method returns collection of review for product with ID == $iProductID and sorted by the "id" field (desc).
```php
    $obList = ReviewCollection::make()->active()->product(10);
```