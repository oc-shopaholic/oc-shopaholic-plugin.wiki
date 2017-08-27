Класс позволяет работать со списками брендов.
Класс BrandCollection является наследником класса [ElementCollection](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementCollection).
Класс BrandCollection возвращает массивы объектов класса [BrandItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/BrandItem)

## Список методов:
### sort()

Метод применяет сортировку по полю "sort_order" для элементов коллекции
```php
    $obList = BrandCollection::make([1,2,10,15])->sort();
```

### active()

Метод применяет фильтр по полю "active" = true для элементов коллекции
```php
    $obList = BrandCollection::make([1,2,10,15])->active();
    $obList;
```

### category($iCategoryID)
  * $iCategoryID - ID категории товаров

Метод применяет фильтр по ID категории.
> Список формируется на основе связи моделей Brand -\> Product -\> Category

```php
    $obList = BrandCollection::make()->category(2);
```