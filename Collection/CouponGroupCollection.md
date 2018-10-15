# CouponGroupCollection class

The class allows to work with a cached list of coupons.

CouponGroupCollection class is available in **[Coupons for Shopaholic](http://octobercms.com/plugin/lovata-couponsshopaholic)** plugin.

The CouponGroupCollection class is extended from [ElementCollection](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementCollection) class.

The CouponGroupCollection class returns arrays of  [CouponGroupItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/CouponGroupItem) class objects.

## Method List:
### promoBlock($iPromoBlockID)
  * $iPromoBlockID - promo block ID

Method applies a filter by the promo block ID.

```php
    $obList = CouponGroupCollection::make()->promoBlock(2);
```