Класс позволяет работать со списками брендов.
Класс BrandCollection является наследником класса [ElementCollection](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementCollection).

## Список методов:
### make($iElementID, $obElement = null)
  * iElementID - ID элемента модели
  * obElement - объект модели, необязательный параметр

Статический метод, необходим для инициализации нового объекта класса ElementItem. Массив данных элемента берется из кеша.
```php
    $obItem = ElementItem::make(1);
    echo $obItem->id;
```