# CampaignCollection class

The class allows to work with a cached list of coupons.

CampaignCollection class is available in **[Campaigns for Shopaholic](http://octobercms.com/plugin/lovata-campaignsshopaholic)** plugin.

The CampaignCollection class is extended from [ElementCollection](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementCollection) class.

The CampaignCollection class returns arrays of  [CampaignItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/CampaignItem) class objects.

## Method List:
### promoBlock($iPromoBlockID)
  * $iPromoBlockID - promo block ID

Method applies a filter by the promo block ID.

```php
    $obList = CampaignCollection::make()->promoBlock(2);
```