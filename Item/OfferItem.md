# OfferItem class

The class allows to work with a cached data array of [Offer](https://github.com/lovata/oc-shopaholic-plugin/wiki/OfferModel) model.

The OfferItem class is extended from [ElementItem](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementItem) class.

## Field list
  * (int) **id**
  * (string) **name**
  * (string) **slug**
  * (string) **code**
  * (string) **preview_text**
  * (array) **preview_image** - array with file data ([see](https://github.com/kharanenka/oc-data-file-model)).
  * (string) **description**
  * (array) **images** - array with file list ([see](https://github.com/kharanenka/oc-data-file-model)).
  * (int) **product_id**
  * ([ProductItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/ProductItem)) **product**
  * (string) **price** - formatted price string (**"1 450,95"**)
  * (float) **price_value** - float price value (**1450.95**)
  * (string) **old_price** - formatted old price string (**"1 710,65"**)
  * (float) **old_price_value** - float old price value (**1710.65**)
  * (string) **currency** - currency value from settings
  * (int) **quantity**