The class allows to work with a list of offers.
The OfferCollection class is derived from [ElementCollection](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementCollection).
The OfferCollection class returns arrays of  [OfferItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/OfferItem) class objects.

## Method List:
### sort($sSorting)

Method sorts the elements of a collection by $sSorting value.
Available sorting value: 'no', 'price|asc', 'price|desc', 'new'.
```php
    $obList = OfferCollection::make([1,2,10,15])->sort('price|desc');
```

### active()

Method applies a filter to the field "active" = true  for the elements of a collection
```php
    $obList = OfferCollection::make([1,2,10,15])->active();
```