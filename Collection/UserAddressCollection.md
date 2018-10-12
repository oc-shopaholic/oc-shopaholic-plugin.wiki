# UserAddressCollection class

The class allows to work with a cached list of user address elements.

UserAddressCollection class is available in **[Orders for Shopaholic](http://octobercms.com/plugin/lovata-ordersshopaholic)** plugin.

The UserAddressCollection class is extended from [ElementCollection](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementCollection) class.

The UserAddressCollection class returns arrays of  [UserAddressItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/UserAddressItem) class objects.

## Method List:
### user($iUserID = null)
  * $iUserID - user ID, by default $iUserID == ID of authorized user

Method applies a filter by the user ID.
```php
    $obList = UserAddressCollection::make()->user(2);
```
```php
    $obList = UserAddressCollection::make()->user();
```