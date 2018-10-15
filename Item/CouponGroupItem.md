# CouponGroupItem class

CouponGroupItem class is available in **[Coupons for Shopaholic](http://octobercms.com/plugin/lovata-couponsshopaholic)** plugin.

The class allows to work with a cached data array of [CouponGroup](https://github.com/lovata/oc-shopaholic-plugin/wiki/CouponGroupModel) model.

The CouponGroupItem class is extended from [ElementItem](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementItem) class.

## Field list
  * (int) **id**
  * (string) **name**
  * (\October\Rain\Argon\Argon) **date_begin**
  * (\October\Rain\Argon\Argon) **date_end**
  * (int) **promo_block_id**
  * ([PromoBlockItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/PromoBlockItem)) **promo_block**
  * (float) **discount_value**
  * (string) **discount_type** - Available values: fixed, percent.
  * ([ProductCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/ProductCollection)) **product**