# PropertyCollection class

The class allows to work with a cached list of properties.

PropertyCollection class is available in **[Properties for Shopaholic](http://octobercms.com/plugin/lovata-propertiesshopaholic)** plugin.

The PropertyCollection class is extended from [ElementCollection](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementCollection) class.

The PropertyCollection class returns arrays of  [PropertyItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/PropertyItem) class objects.

## Method List:
### sort()

Method sorts the elements of a collection by the "sort_order" field.
```php
    $obList = PropertyCollection::make([1,2,10,15])->sort();
```

### active()

Method applies a filter to the field "active" = true  for the elements of a collection.
```php
    $obList = PropertyCollection::make([1,2,10,15])->active();
```

### group($iGroupID)

Method returns new collection with filtered properties. Method used pivot field "groups" of relation between
[Category](https://github.com/lovata/oc-shopaholic-plugin/wiki/CategoryModel) model
and [Product](https://github.com/lovata/oc-shopaholic-plugin/wiki/ProductModel) model
or [Offer](https://github.com/lovata/oc-shopaholic-plugin/wiki/OfferModel) model.
```php
    $obList = PropertyCollection::make([1,2,10,15])->group(2);
```

### getGroupList()

Method returns [GroupCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/PropertyGroupCollection) object.
Method used pivot field "groups" of relation between
[Category](https://github.com/lovata/oc-shopaholic-plugin/wiki/CategoryModel) model
and [Product](https://github.com/lovata/oc-shopaholic-plugin/wiki/ProductModel) model
or [Offer](https://github.com/lovata/oc-shopaholic-plugin/wiki/OfferModel) model.
```php
    $obGroupList = PropertyCollection::make([1,2,10,15])->getGroupList();
```

### code($arCodeList)
  * (array|string) $arCodeList - array or string with property code

Method returns new collection with filtered properties by "code" field.
```php
    $obList = PropertyCollection::make([1,2,10,15])->code('test');
```
```php
    $obList = PropertyCollection::make([1,2,10,15])->code(['test', 'main']);
```

### getByCode($sCode)

Method return [PropertyItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/PropertyPropertyItem) class object with code value == $sCode.
```php
    $obItem = PropertyCollection::make([1,2,10,15])->getByCode('main');
``` 