# PropertyValueCollection class

The class allows to work with a cached list of property values.

PropertyValueCollection class is available in **[Properties for Shopaholic](http://octobercms.com/plugin/lovata-propertiesshopaholic)** plugin.

The PropertyValueCollection class is extended from [ElementCollection](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementCollection) class.

The PropertyValueCollection class returns arrays of  [PropertyValueItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/PropertyValueItem) class objects.

## Method List:
### propertyHasValue($iPropertyID)

Method returns true, if collection has not empty value for property with ID == $iPropertyID.
```php
    $obList = PropertyValueCollection::make([1,2,10,15]);
    if($obList->propertyHasValue(2)) {
        //...
    }
```

### notEmpty()

Method removes items with empty value from collection.
```php
    $obList = PropertyValueCollection::make([1,2,10,15])->notEmpty();
```

### unique()

Method removes items with not unique value from collection.
```php
    $obList = PropertyValueCollection::make([1,2,10,15])->unique();
```

### sort()

Method sorts the elements of a collection by the "value" field.
```php
    $obList = PropertyValueCollection::make([1,2,10,15])->sort();
```

### getValueString($sSeparator = ', ')

Method returns string with property values.
```php
    $obList = PropertyValueCollection::make([1,2,10,15])->sort();
    
    echo $obList->getValueString();
    //result string: 'test1, test2, test10, test15'
    
    echo $obList->getValueString('-');
    //result string: 'test1-test2-test10-test15'
```