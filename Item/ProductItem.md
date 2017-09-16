# ProductItem class

The class allows to work with a cached data array of [Product](https://github.com/lovata/oc-shopaholic-plugin/wiki/ProductModel) model.

The ProductItem class is extended from [ElementItem](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementItem) class.

## Field list
  * (int) **id**
  * (string) **name**
  * (string) **slug**
  * (string) **code**
  * (string) **preview_text**
  * (array) **preview_image** - array with file data ([see](https://github.com/kharanenka/oc-data-file-model)).
  * (string) **description**
  * (array) **images** - array with file list ([see](https://github.com/kharanenka/oc-data-file-model)).
  * (int) **category_id**
  * [CategoryItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/CategoryItem) category
  * (int) **brand_id**
  * [BrandItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/BrandItem) brand
  * (array) **offer_id_list** - **active** offer ID list
  * ([OfferCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/OfferCollection)) **offer** - collection with **active** offers