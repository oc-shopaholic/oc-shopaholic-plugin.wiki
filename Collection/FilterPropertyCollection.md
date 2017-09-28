# FilterPropertyCollection class

The class allows to work with a cached list of properties and renders filter panel with properties.

FilterPropertyCollection class is available in **[Filter for Shopaholic](http://octobercms.com/plugin/lovata-filtershopaholic)** plugin.

The PropertyCollection class is extended from [PropertyCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/PropertyCollection) class.

The PropertyCollection class returns arrays of  [PropertyItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/PropertyItem) class objects.

## Method List:

### type($sFilterType)

Method returns new collection with filtered properties. Method used pivot field "filter_type" of relation between
[Category](https://github.com/lovata/oc-shopaholic-plugin/wiki/CategoryModel) model
and [Product](https://github.com/lovata/oc-shopaholic-plugin/wiki/ProductModel) model
or [Offer](https://github.com/lovata/oc-shopaholic-plugin/wiki/OfferModel) model.
```php

    $obCategory = CategoryItem::make(1);
    $obPropertyList = $obCategory->product_filter_property;
    
    $obCheckboxFilterList = $obPropertyList->type('checkbox');
```

### getFilterType($iPropertyID)

Method returns filter type for property with ID = $iPropertyID. Method used pivot field "filter_type" of relation between
[Category](https://github.com/lovata/oc-shopaholic-plugin/wiki/CategoryModel) model
and [Product](https://github.com/lovata/oc-shopaholic-plugin/wiki/ProductModel) model
or [Offer](https://github.com/lovata/oc-shopaholic-plugin/wiki/OfferModel) model.
```php

    $obCategory = CategoryItem::make(1);
    $obPropertyList = $obCategory->product_filter_property;
    
    foreach($obPropertyList as $obPropertyItem) {
        echo $obPropertyList->getFilterType($obPropertyItem->id);
    }
```

### getFilterName($iPropertyID)

Method returns filter name for property with ID = $iPropertyID.
Method returns property name, if pivot field "filter_name" is empty.
Method used pivot field "filter_name" of relation between
[Category](https://github.com/lovata/oc-shopaholic-plugin/wiki/CategoryModel) model
and [Product](https://github.com/lovata/oc-shopaholic-plugin/wiki/ProductModel) model
or [Offer](https://github.com/lovata/oc-shopaholic-plugin/wiki/OfferModel) model.
```php

    $obCategory = CategoryItem::make(1);
    $obPropertyList = $obCategory->product_filter_property;
    
    foreach($obPropertyList as $obPropertyItem) {
        echo $obPropertyList->getFilterName($obPropertyItem->id);
    }
```