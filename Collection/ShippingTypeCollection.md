# ShippingTypeCollection class

The class allows to work with a cached list of payment methods.

ShippingTypeCollection class is available in **[Orders for Shopaholic](http://octobercms.com/plugin/lovata-ordersshopaholic)** plugin.

The ShippingTypeCollection class is extended from [ElementCollection](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementCollection) class.

The ShippingTypeCollection class returns arrays of  [ShippingTypeItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/ShippingTypeItem) class objects.

## Method List:
### sort()

Method sorts the elements of a collection by the "sort_order" field.
```php
    $obList = ShippingTypeCollection::make([1,2,10,15])->sort();
```

### active()

Method applies a filter to the field "active" = true  for the elements of a collection
```php
    $obList = ShippingTypeCollection::make([1,2,10,15])->active();
```

### available($arData = [])

Method removes shipping types from collection that are not approved via restrictions.
```php
    $obList = ShippingTypeCollection::make([1,2,10,15])->available(['state' => 'NY']);
```