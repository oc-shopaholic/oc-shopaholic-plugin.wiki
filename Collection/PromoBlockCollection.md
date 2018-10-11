# PromoBlockCollection class

The class allows to work with a cached list of promo blocks.

The PromoBlockCollection class is extended from [ElementCollection](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementCollection) class.

The PromoBlockCollection class returns arrays of  [PromoBlockItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/PromoBlockItem) class objects.

## Method List:
### sort($sSorting)

Method sorts the elements of a collection by $sSorting value.
Available sorting value:
  * 'default' - default value, sorting by sort_order field value
  * 'date_begin|asc'
  * 'date_begin|desc'
  * 'date_end|asc'
  * 'date_end|desc'
```php
    $obList = PromoBlockCollection::make([1,2,10,15])->sort('date_begin|desc');
```

### active()

Method applies a filter to the field "active" = true  for the elements of a collection
```php
    $obList = PromoBlockCollection::make([1,2,10,15])->active();
```

### hidden()

Method applies a filter to the field "hidden" = true  for the elements of a collection
```php
    $obList = PromoBlockCollection::make([1,2,10,15])->hidden();
```

### notHidden()

Method applies a filter to the field "hidden" = false  for the elements of a collection
```php
    $obList = PromoBlockCollection::make([1,2,10,15])->notHidden();
```