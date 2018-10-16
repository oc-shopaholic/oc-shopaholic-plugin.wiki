# DiscountCollection class

The class allows to work with a cached list of coupons.

DiscountCollection class is available in **[Discounts for Shopaholic](http://octobercms.com/plugin/lovata-discountsshopaholic)** plugin.

The DiscountCollection class is extended from [ElementCollection](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementCollection) class.

The DiscountCollection class returns arrays of  [DiscountItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/DiscountItem) class objects.

## Method List:
### promoBlock($iPromoBlockID)
  * $iPromoBlockID - promo block ID

Method applies a filter by the promo block ID.

```php
    $obList = DiscountCollection::make()->promoBlock(2);
```