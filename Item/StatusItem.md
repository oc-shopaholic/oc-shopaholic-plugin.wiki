# StatusItem class

StatusItem class is available in **[Orders for Shopaholic](http://octobercms.com/plugin/lovata-ordersshopaholic)** plugin.

The class allows to work with a cached data array of [Status](https://github.com/lovata/oc-shopaholic-plugin/wiki/StatusModel) model.

The StatusItem class is extended from [ElementItem](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementItem) class.

## Field list
  * (int) **id**
  * (string) **name**
  * (string) **name_for_user**
  * (string) **code**
  * (string) **preview_text**
  * (bool) **is_user_show**
  * (int) **user_status_id**
  * (StatusItem) **user_status**