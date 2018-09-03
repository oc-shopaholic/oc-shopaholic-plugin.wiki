# PropertyValueItem class

PropertyValueItem class is available in **[Properties for Shopaholic](http://octobercms.com/plugin/lovata-propertiesshopaholic)** plugin.

The class allows to work with a cached data array of [PropertyValue](https://github.com/lovata/oc-shopaholic-plugin/wiki/PropertyValueModel) model.

The PropertyValueItem class is extended from [ElementItem](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementItem) class.

## Field list
  * (int) **id**
  * (string) **value**
  * (string) **slug**
  
## Method list

### isDisabled($obProductList, $obOfferList = null)
  *  ([ProductCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/ProductCollection)) $obProductList - filtered product collection
  *  ([OfferCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/OfferCollection)) $obOfferList - filtered offer collection
The method returns true, if you apply filter with value == $this->slug, then filtered product collection will not be empty.