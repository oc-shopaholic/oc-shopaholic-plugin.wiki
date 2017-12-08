# TagCollection class

The class allows to work with a cached list of tags.

TagCollection class is available in **[Tags for Shopaholic](http://octobercms.com/plugin/lovata-tagsshopaholic)** plugin.

The TagCollection class is extended from [ElementCollection](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementCollection) class.

The TagCollection class returns arrays of  [TagItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/TagItem) class objects.

## Method List:
### sort()

Method sorts the elements of a collection by the "sort_order" field.
```php
    $obList = TagCollection::make([1,2,10,15])->sort();
```

### active()

Method applies a filter to the field "active" = true  for the elements of a collection.
```php
    $obList = TagCollection::make([1,2,10,15])->active();
```

### category($iCategoryID)
  * $iCategoryID - category ID

Method applies a filter by the category ID.

```php
    $obList = TagCollection::make()->category(2);
```