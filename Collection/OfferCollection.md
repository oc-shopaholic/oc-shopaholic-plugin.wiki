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

### getTotalQuantity()

The method returns the total quantity of offers.
```php
    $iTotalQuantity = OfferCollection::make([1,2,10,15])->getTotalQuantity();
```

## Plugin extension "Filter for shopaholic"

**[Filter for Shopaholic](http://octobercms.com/plugin/lovata-filtershopaholic)** plugin adds methods:

### filterByPrice($fStartPrice, $fStopPrice, $iPriceTypeID = null)

Method applies a filter by range of price value from $fStartPrice to $fStopPrice.
If $fStartPrice has empty value, then method applies a filter by range of price value from 0 to $fStopPrice.
If $fStopPrice has empty value, then method applies a filter by range of price value from $fStartPrice.
If $fStopPrice and $fStartPrice has empty value, then method isn't  apply a filter by range of price value.

```php
    $obList = OfferCollection::make([1,2,10,15])->filterByPrice(10, 15);
```

### filterByDiscount()

Method applies a filter and returns offer list with offers that have a discount.
```php
    $obList = OfferCollection::make([1,2,10,15])->filterByDiscount();
```

### filterByQuantity()

Method applies a filter and returns offer list with offers that have a quantity value > 0.
```php
    $obList = OfferCollection::make([1,2,10,15])->filterByQuantity();
```

### filterByProperty($arFilterList, $obPropertyList)
  * $arFilterList - array with filter values
  * $obPropertyList - object [FilterPropertyCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/FilterPropertyCollection)

Method works only with **[Properties for Shopaholic](http://octobercms.com/plugin/lovata-propertiesshopaholic)** plugin.
Method applies a filter by offer properties.

You needs to prepare array $arFilterList in format:
```php
    $arFilterList = [
        '12' => [ //Property ID
            'green', 'blue' //Array with values of properties for filtration
        ],
        15 => [
            10, 14 //Array with range of values (only for filter with type 'between')
        ],
    ];
```

You needs to get $obPropertyList object from current category item:
```php
    $obCategory = CategoryItem.make(10);
    $obPropertyList = $obCategory.offer_filter_property;
    
    $obList = OfferCollection::make([1,2,10,15])->filterByProperty($arFilterList, $obPropertyList);
```