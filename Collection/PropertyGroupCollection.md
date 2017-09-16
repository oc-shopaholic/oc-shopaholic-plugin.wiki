# GroupCollection class

The class allows to work with a cached list of property groups.

GroupCollection class is available in **[Properties for Shopaholic](http://octobercms.com/plugin/lovata-propertiesshopaholic)** plugin.

The GroupCollection class is extended from [ElementCollection](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementCollection) class.

The GroupCollection class returns arrays of  [GroupItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/PropertyGroupItem) class objects.

## Method List:
### sort()

Method sorts the elements of a collection by the "sort_order" field.
```php
    $obList = GroupCollection::make([1,2,10,15])->sort();
```

### hasCode($sCode)

Method return true, if collection has [GroupItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/PropertyGroupItem) class object with code value == $sCode.
```php
    $obList = GroupCollection::make([1,2,10,15]);
    if($obList->hasCode('main')) {
        //...
    }
```

### getByCode($sCode)

Method return [GroupItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/PropertyGroupItem) class object with code value == $sCode.
```php
    $obItem = GroupCollection::make([1,2,10,15])->getByCode('main');
``` 