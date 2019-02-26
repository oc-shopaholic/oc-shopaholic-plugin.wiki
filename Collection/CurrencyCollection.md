# CurrencyCollection class

The class allows to work with a cached list of currencies.

The CurrencyCollection class is extended from [ElementCollection](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementCollection) class.

The CurrencyCollection class returns arrays of  [CurrencyItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/CurrencyItem) class objects.

## Method List:
### sort()

Method sorts the elements of a collection by the "sort_order" field.
```php
    $obList = CurrencyCollection::make([1,2,10,15])->sort();
```

### active()

Method applies a filter to the field "active" = true  for the elements of a collection.
```php
    $obList = CurrencyCollection::make([1,2,10,15])->active();
```