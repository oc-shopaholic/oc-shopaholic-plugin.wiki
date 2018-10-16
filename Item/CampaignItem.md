# CampaignItem class

CampaignItem class is available in **[Campaigns for Shopaholic](http://octobercms.com/plugin/lovata-campaignsshopaholic)** plugin.

The class allows to work with a cached data array of [Campaign](https://github.com/lovata/oc-shopaholic-plugin/wiki/CampaignModel) model.

The CampaignItem class is extended from [ElementItem](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementItem) class.

## Field list
  * (int) **id**
  * (string) **name**
  * (\October\Rain\Argon\Argon) **date_begin**
  * (\October\Rain\Argon\Argon) **date_end**
  * (int) **promo_block_id**
  * ([PromoBlockItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/PromoBlockItem)) **promo_block**
  * (float) **discount_value**
  * (string) **discount_type** - Available values: fixed, percent.
  * (string) **preview_text**
  * (string) **description**
  * ([ProductCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/ProductCollection)) **product**