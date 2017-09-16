# CategoryItem class

The class allows to work with a cached data array of [Category](https://github.com/lovata/oc-shopaholic-plugin/wiki/CategoryModel) model.

The CategoryItem class is extended from [ElementItem](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementItem) class.

## Field list
  * (int) **id**
  * (string) **name**
  * (string) **slug**
  * (string) **code**
  * (string) **preview_text**
  * (array) **preview_image** - array with file data ([see](https://github.com/kharanenka/oc-data-file-model)).
  * (string) **description**
  * (array) **images** - array with file list ([see](https://github.com/kharanenka/oc-data-file-model)).
  * (int) **nest_depth**
  * (int) **product_count**
  * (int) **parent_id**
  * [CategoryItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/CategoryItem) **parent** - object of parent category
  * (array) **children_id_list** - array with **active** children category ID list
  * [CategoryCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/CategoryCollection) **children** - collection with **active** children category