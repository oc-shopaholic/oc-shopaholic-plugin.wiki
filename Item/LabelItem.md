# LabelItem class

LabelItem class is available in **[Labels for Shopaholic](http://octobercms.com/plugin/lovata-labelsshopaholic)** plugin.

The class allows to work with a cached data array of [Label](https://github.com/lovata/oc-shopaholic-plugin/wiki/LabelModel) model.

The LabelItem class is extended from [ElementItem](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementItem) class.

## Field list
  * (int) **id**
  * (string) **name**
  * (string) **slug**
  * (string) **code**
  * \System\Models\File **image**
  * (string) **description**
  * [ProductCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/ProductCollection) product
  
## Method List:

### getPageUrl($sPageCode = 'label'')
  * $sPageCode - page file name

The method returns the URL of the page. The method gets LabelPage component attached on the page and compiles parameter :slug to generate the URL.