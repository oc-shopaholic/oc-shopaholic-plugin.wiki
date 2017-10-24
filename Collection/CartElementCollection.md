# CartElementCollection class

The class allows to work with a cached list of cart elements.

CartElementCollection class is available in **[Orders for Shopaholic](http://octobercms.com/plugin/lovata-ordersshopaholic)** plugin.

The CartElementCollection class is extended from [ElementCollection](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementCollection) class.

The CartElementCollection class returns arrays of  [CartElementItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/CartElementItem) class objects.

## Method List:
### hasProduct($iProductID)

Method returns true, if collection has product with ID = $iProductID
```php
    $obList = CartElementCollection::make([1,2,10,15]);
    return $obList->hasProduct(2);
```

### hasOffer($iOfferID)

Method returns true, if collection has offer with ID = $iOfferID
```php
    $obList = CartElementCollection::make([1,2,10,15]);
    return $obList->hasOffer(2);
```

### getTotalPrice()

Method returns formatted total price string (**"1 450,95"**)
```php
    $obList = CartElementCollection::make([1,2,10,15]);
    echo $obList->getTotalPrice();
```

### getTotalPriceValue()

Method returns float total price value (**1450.95**)
```php
    $obList = CartElementCollection::make([1,2,10,15]);
    echo $obList->getTotalPriceValue();
```

### getCurrency()

Method returns currency value from settings
```php
    $obList = CartElementCollection::make([1,2,10,15]);
    echo $obList->getCurrency();
```

