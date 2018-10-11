# PromoBlockItem class

The class allows to work with a cached data array of [PromoBlock](https://github.com/lovata/oc-shopaholic-plugin/wiki/PromoBlockModel) model.

The PromoBlockItem class is extended from [ElementItem](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementItem) class.

## Field list
  * (int) **id**
  * (string) **name**
  * (string) **slug**
  * (string) **code**
  * (string) **type**
  * (\October\Rain\Argon\Argon) **date_begin**
  * (\October\Rain\Argon\Argon) **date_end**
  
  * (string) **preview_text**
  * \System\Models\File **preview_image**
  * (string) **description**
  * \October\Rain\Database\Collection|\System\Models\File[] **images**
  * ([ProductCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/ProductCollection)) **product**
  
## Method List:

### getPageUrl($sPageCode = 'promo-block'')
  * $sPageCode - page file name

The method returns the URL of the page. The method gets PromoBlockPage component attached on the page and compiles parameter :slug to generate the URL.