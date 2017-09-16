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