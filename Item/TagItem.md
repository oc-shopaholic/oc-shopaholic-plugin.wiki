# TagItem class

TagItem class is available in **[Tags for Shopaholic](http://octobercms.com/plugin/lovata-tagsshopaholic)** plugin.

The class allows to work with a cached data array of [Tag](https://github.com/lovata/oc-shopaholic-plugin/wiki/TagModel) model.

The TagItem class is extended from [ElementItem](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementItem) class.

## Field list
  * (int) **id**
  * (string) **name**
  * (string) **slug**
  * (string) **static_slug**
  * (string) **preview_text**
  * (array) **preview_image** - array with file data ([see](https://github.com/kharanenka/oc-data-file-model)).
  * (string) **description**
  * (array) **images** - array with file list ([see](https://github.com/kharanenka/oc-data-file-model)).
  * (int) **category_id**
  * [CategoryItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/CategoryItem) category
  * (array) **product_id_list**
  * [ProductCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/ProductCollection) product