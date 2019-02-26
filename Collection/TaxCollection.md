# TaxCollection class

The class allows to work with a cached list of taxes.

The TaxCollection class is extended from [ElementCollection](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementCollection) class.

The TaxCollection class returns arrays of  [TaxItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/TaxItem) class objects.

## Method List:
### sort()

Method sorts the elements of a collection by the "sort_order" field.
```php
    $obList = TaxCollection::make([1,2,10,15])->sort();
```

### active()

Method applies a filter to the field "active" = true  for the elements of a collection.
```php
    $obList = TaxCollection::make([1,2,10,15])->active();
```