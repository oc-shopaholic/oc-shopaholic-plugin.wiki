# OrderCollection class

The class allows to work with a cached list of orders.

OrderCollection class is available in **[Orders for Shopaholic](http://octobercms.com/plugin/lovata-ordersshopaholic)** plugin.

The OrderCollection class is extended from [ElementCollection](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementCollection) class.

The OrderCollection class returns arrays of  [OrderItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/OrderItem) class objects.

## Method List:
### user($iUserID = null)
  * $iUserID - user ID, by default $iUserID == ID of authorized user

Method applies a filter by the user ID.
```php
    $obList = OrderCollection::make()->user(2);
```
```php
    $obList = OrderCollection::make()->user();
```

### status($iStatusID, $iUserID = null)
  * $iStatusID - status ID
  * $iUserID - user ID

Method applies a filter by the status ID and the user ID.
```php
    $obList = OrderCollection::make()->status(2);
```
```php
    $obList = OrderCollection::make()->status(4, 2);
```

### shippingType($iShippingTypeID, $iUserID = null)
  * $iShippingTypeID - shipping type ID
  * $iUserID - user ID

Method applies a filter by the shipping type ID and the user ID.
```php
    $obList = OrderCollection::make()->shippingType(2);
```
```php
    $obList = OrderCollection::make()->shippingType(4, 2);
```

### paymentMethod($iPaymentMethodID, $iUserID = null)
  * $iPaymentMethodID - payment method ID
  * $iUserID - user ID

Method applies a filter by the payment method ID and the user ID.
```php
    $obList = OrderCollection::make()->paymentMethod(2);
```
```php
    $obList = OrderCollection::make()->paymentMethod(4, 2);
```