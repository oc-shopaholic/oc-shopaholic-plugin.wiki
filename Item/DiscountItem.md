# DiscountItem class

DiscountItem class is available in **[Discounts for Shopaholic](http://octobercms.com/plugin/lovata-discountsshopaholic)** plugin.

The class allows to work with a cached data array of [Discount](https://github.com/lovata/oc-shopaholic-plugin/wiki/DiscountModel) model.

The DiscountItem class is extended from [ElementItem](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementItem) class.

## Field list
  * (int) **id**
  * (string) **name**
  * (string) **code**
  * (\October\Rain\Argon\Argon) **date_begin**
  * (\October\Rain\Argon\Argon) **date_end**
  * (int) **promo_block_id**
  * ([PromoBlockItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/PromoBlockItem)) **promo_block**
  * (float) **discount_value**
  * (string) **discount_type** - Available values: fixed, percent.
  * (string) **preview_text**
  * (string) **description**
  * ([ProductCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/ProductCollection)) **product**