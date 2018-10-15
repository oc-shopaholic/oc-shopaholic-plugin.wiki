# CouponCollection class

The class allows to work with a cached list of coupons.

CouponCollection class is available in **[Coupons for Shopaholic](http://octobercms.com/plugin/lovata-couponsshopaholic)** plugin.

The CouponCollection class is extended from [ElementCollection](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementCollection) class.

The CouponCollection class returns arrays of  [CouponItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/CouponItem) class objects.

## Method List:
### group($iCouponGroupID)
  * $iCouponGroupID - coupon group ID

Method applies a filter by the coupon group ID.

```php
    $obList = CouponCollection::make()->group(2);
```

### hidden()

Method applies a filter to the field "hidden" = true for the elements of a collection.
```php
    $obList = CouponCollection::make([1,2,10,15])->hidden();
```

### notHidden()

Method applies a filter to the field "hidden" = false for the elements of a collection.
```php
    $obList = CouponCollection::make([1,2,10,15])->notHidden();
```

### visibleToUser($iUserID)
  * $iUserID - user ID

Method returns a list of coupons visible to the user.

```php
    $obList = CouponCollection::make()->visibleToUser(2);
```