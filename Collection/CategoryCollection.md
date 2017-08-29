The class allows to work with a list of categories.
The CategoryCollection class is derived from [ElementCollection](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementCollection).
The CategoryCollection class returns arrays of  [CategoryItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/CategoryItem) class objects.

## Method List:
### tree()

Метод возвращает список категорий верхнего уровня.
```php
    $obList = CategoryCollection::make()->tree();
```