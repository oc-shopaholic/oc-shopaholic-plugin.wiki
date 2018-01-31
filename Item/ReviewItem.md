# ReviewItem class


ReviewItem class is available in **[Reviews for Shopaholic](http://octobercms.com/plugin/lovata-reviewsshopaholic)** plugin.

Review model is available in **[Review for Shopaholic](http://octobercms.com/plugin/lovata-reviewsshopaholic)** plugin.

The class allows to work with a cached data array of [Review](https://github.com/lovata/oc-shopaholic-plugin/wiki/ReviewModel) model.

The ReviewItem class is extended from [ElementItem](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementItem) class.

## Field list
  * (int) **id**
  * (string) **name**
  * (string) **email**
  * (string) **phone**
  * (int) **rating**
  * \October\Rain\Argon\Argon $created_at
  * (string) **comment**
  * (int) **product_id**
  * ([ProductItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/ProductItem)) **product**
