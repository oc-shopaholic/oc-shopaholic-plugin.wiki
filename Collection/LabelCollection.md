# LabelCollection class

The class allows to work with a cached list of labels.

LabelCollection class is available in **[Labels for Shopaholic](http://octobercms.com/plugin/lovata-labelsshopaholic)** plugin.

The LabelCollection class is extended from [ElementCollection](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementCollection) class.

The LabelCollection class returns arrays of  [LabelItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/LabelItem) class objects.

## Method List:
### sort()

Method sorts the elements of a collection by the "sort_order" field.
```php
    $obList = LabelCollection::make([1,2,10,15])->sort();
```

### active()

Method applies a filter to the field "active" = true  for the elements of a collection.
```php
    $obList = LabelCollection::make([1,2,10,15])->active();
```

### product($iProductID)
  * $iProductID - product ID

Method applies a filter by the product ID.

```php
    $obList = LabelCollection::make()->product(2);
```

### getByCode($sCode)

Method return [LabelItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/LabelItem) class object with code value == $sCode.
```php
    $obItem = LabelCollection::make([1,2,10,15])->getByCode('new');
``` 