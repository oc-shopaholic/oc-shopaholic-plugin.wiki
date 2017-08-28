The class allows to work with a list of brands.
The BrandCollection class is derived from [ElementCollection](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementCollection).
The BrandCollection class returns arrays of  [BrandItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/BrandItem) class objects.

## Список методов:
### sort()

Method sorts the elements of a collection by the "sort_order" field.
```php
    $obList = BrandCollection::make([1,2,10,15])->sort();
```

### active()

Method applies a filter to the field "active" = true  for the elements of a collection
```php
    $obList = BrandCollection::make([1,2,10,15])->active();
```

### category($iCategoryID)
  * $iCategoryID - product category ID

Method applies a filter by the category ID.
> The list is created based on the connection of models Brand -\> Product -\> Category

```php
    $obList = BrandCollection::make()->category(2);
```