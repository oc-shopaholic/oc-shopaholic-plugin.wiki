# TaxItem class

The class allows to work with a cached data array of [Tax](https://github.com/lovata/oc-shopaholic-plugin/wiki/TaxModel) model.

The TaxItem class is extended from [ElementItem](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementItem) class.

## Field list
  * (int) **id**
  * (bool) **is_global**
  * (string) **name**
  * (string) **description**
  * (float) **percent**
  * (array) **category_id_list**
  * (array) **product_id_list**
  * (array) **country_id_list**
  * (array) **state_id_list**
  * (bool) **applied_to_shipping_price**