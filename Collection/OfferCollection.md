# OfferCollection class

The class allows to work with a cached list of offers.

The OfferCollection class is extended from [ElementCollection](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementCollection) class.

The OfferCollection class returns arrays of  [OfferItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/OfferItem) class objects.

## Method List:
### sort($sSorting)

Method sorts the elements of a collection by $sSorting value.
Available sorting value:
  * 'no' - default value
  * 'price|asc'
  * 'price|desc'
  * 'new'
```php
    $obList = OfferCollection::make([1,2,10,15])->sort('price|desc');
```

### active()

Method applies a filter to the field "active" = true  for the elements of a collection
```php
    $obList = OfferCollection::make([1,2,10,15])->active();
```

## Plugin extension "Filter for shopaholic"

**[Filter for Shopaholic](http://octobercms.com/plugin/lovata-filtershopaholic)** plugin adds methods:

### filterByPrice($fStartPrice, $fStopPrice)

Method applies a filter by range of price value from $fStartPrice to $fStopPrice.
If $fStartPrice has empty value, then method applies a filter by range of price value from 0 to $fStopPrice.
If $fStopPrice has empty value, then method applies a filter by range of price value from $fStartPrice.
If $fStopPrice and $fStartPrice has empty value, then method isn't  apply a filter by range of price value.

### filterByProperty($arFilterList, $obPropertyList)