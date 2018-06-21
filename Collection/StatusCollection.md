# StatusCollection class

The class allows to work with a cached list of payment methods.

StatusCollection class is available in **[Orders for Shopaholic](http://octobercms.com/plugin/lovata-ordersshopaholic)** plugin.

The StatusCollection class is extended from [ElementCollection](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementCollection) class.

The StatusCollection class returns arrays of  [StatusItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/StatusItem) class objects.

## Method List:
### sort()

Method sorts the elements of a collection by the "sort_order" field.
```php
    $obList = StatusCollection::make([1,2,10,15])->sort();
```

### isUserShow()

Method applies a filter to the field "is_user_show" = true  for the elements of a collection
```php
    $obList = StatusCollection::make([1,2,10,15])->isUserShow();
```