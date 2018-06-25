# BrandItem class

The class allows to work with a cached data array of [Brand](https://github.com/lovata/oc-shopaholic-plugin/wiki/BrandModel) model.

The BrandItem class is extended from [ElementItem](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementItem) class.

## Field list
  * (int) **id**
  * (string) **name**
  * (string) **slug**
  * (string) **code**
  * (string) **preview_text**
  * \System\Models\File **preview_image**
  * (string) **description**
  * \October\Rain\Database\Collection|\System\Models\File[] **images**

## Method List:

### getPageUrl($sPageCode = 'brand'')
  * $sPageCode - page file name

The method returns the URL of the page. The method gets BrandPage component attached on the page and compiles parameter :slug to generate the URL.