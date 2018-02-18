# BrandCollection class

The class allows to work with a cached list of brands.

The BrandCollection class is extended from [ElementCollection](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementCollection) class.

The BrandCollection class returns arrays of  [BrandItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/BrandItem) class objects.

## Method List:
### sort()

Method sorts the elements of a collection by the "sort_order" field.
```php
    $obList = BrandCollection::make([1,2,10,15])->sort();
```

### active()

Method applies a filter to the field "active" = true  for the elements of a collection.
```php
    $obList = BrandCollection::make([1,2,10,15])->active();
```

### category($iCategoryID)
  * $iCategoryID - product category ID

Method applies a filter by the category ID.
> The list is created based on the relations of models: Brand -\> Product -\> Category

```php
    $obList = BrandCollection::make()->category(2);
```

## Plugin extension "Search for shopaholic", "Sphinx for shopaholic"

**[Search for Shopaholic](http://octobercms.com/plugin/lovata-searchshopaholic)**, **[Sphinx for shopaholic](http://octobercms.com/plugin/lovata-sphinxshopaholic)** plugins adds method:

### search($sSearchString)
  * $sSearchString - search string

Method search elements by name, preview_text, description, search_synonym, search_content fields.
```php
    $obList = ProductCollection::make()->search('test search');
```