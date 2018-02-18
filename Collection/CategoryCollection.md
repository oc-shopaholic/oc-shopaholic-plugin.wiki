# CategoryCollection class

The class allows to work with a cached list of categories.

The CategoryCollection class is extended from [ElementCollection](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementCollection) class.

The CategoryCollection class returns arrays of  [CategoryItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/CategoryItem) class objects.

## Method List:
### tree()

Method returns category list of top level. Method returns only active categories.
```php
    $obList = CategoryCollection::make()->tree();
```

## Plugin extension "Search for shopaholic", "Sphinx for shopaholic"

**[Search for Shopaholic](http://octobercms.com/plugin/lovata-searchshopaholic)**, **[Sphinx for shopaholic](http://octobercms.com/plugin/lovata-sphinxshopaholic)** plugins adds method:

### search($sSearchString)
  * $sSearchString - search string

Method search elements by name, preview_text, description, search_synonym, search_content fields.
```php
    $obList = ProductCollection::make()->search('test search');
```