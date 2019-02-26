# CartPositionCollection class

The class allows to work with a cached list of cart elements.

CartPositionCollection class is available in **[Orders for Shopaholic](http://octobercms.com/plugin/lovata-ordersshopaholic)** plugin.

The CartPositionCollection class is extended from [ElementCollection](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementCollection) class.

The CartPositionCollection class returns arrays of  [CartPositionItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/CartPositionItem) class objects.

## Method List:
### hasProduct($iProductID)

Method returns true, if collection has product with ID = $iProductID
```php
    $obList = CartPositionCollection::make([1,2,10,15]);
    return $obList->hasProduct(2);
```

### hasOffer($iOfferID)

Method returns true, if collection has offer with ID = $iOfferID
```php
    $obList = CartPositionCollection::make([1,2,10,15]);
    return $obList->hasOffer(2);
```

### getTotalPrice()

Method returns formatted total price string (**"1 450,95"**)
```php
    $obList = CartPositionCollection::make([1,2,10,15]);
    echo $obList->getTotalPrice();
```

### getTotalPriceValue()

Method returns float total price value (**1450.95**)
```php
    $obList = CartPositionCollection::make([1,2,10,15]);
    echo $obList->getTotalPriceValue();
```

### getOldTotalPrice()

Method returns formatted total price string without discounts (**"1 650,95"**)
```php
    $obList = CartPositionCollection::make([1,2,10,15]);
    echo $obList->getOldTotalPrice();
```

### getOldTotalPriceValue()

Method returns float total price value without discounts (**1650.95**)
```php
    $obList = CartPositionCollection::make([1,2,10,15]);
    echo $obList->getOldTotalPriceValue();
```

### getDiscountTotalPrice()

Method returns formatted discount price string (**"200,00"**)
```php
    $obList = CartPositionCollection::make([1,2,10,15]);
    echo $obList->getDiscountTotalPrice();
```

### getDiscountTotalPriceValue()

Method returns float discount price value (**200**)
```php
    $obList = CartPositionCollection::make([1,2,10,15]);
    echo $obList->getDiscountTotalPriceValue();
```

### getTotalPriceData()

Method returns [PriceContainer](https://github.com/lovata/oc-shopaholic-plugin/wiki/PriceContainer) class object.
```php
    $obList = CartPositionCollection::make([1,2,10,15]);
    echo $obList->getTotalPriceData();
```

### getCurrency()

Method returns active currency symbol
```php
    $obList = CartPositionCollection::make([1,2,10,15]);
    echo $obList->getCurrency();
```

### getCurrencyCode()

Method returns active currency code
```php
    $obList = CartPositionCollection::make([1,2,10,15]);
    echo $obList->getCurrencyCode();
```

### getTotalQuantity()

The method returns the total quantity of cart positions.
```php
    $iTotalQuantity = CartPositionCollection::make([1,2,10,15])->getTotalQuantity();
```

