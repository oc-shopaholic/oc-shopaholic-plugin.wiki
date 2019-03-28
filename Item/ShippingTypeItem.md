# ShippingTypeItem class

ShippingTypeItem class is available in **[Orders for Shopaholic](http://octobercms.com/plugin/lovata-ordersshopaholic)** plugin.

The class allows to work with a cached data array of [ShippingType](https://github.com/lovata/oc-shopaholic-plugin/wiki/ShippingTypeModel) model.

The ShippingTypeItem class is extended from [ElementItem](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementItem) class.

## Field list
  * (int) **id**
  * (string) **name**
  * (string) **code**
  * (string) **preview_text**
  * (array) **property**
  * (array) **restriction**
  * (string) **api_class**
  * (\Lovata\OrdersShopaholic\Interfaces\ShippingPriceProcessorInterface) **api**
  * (string) **currency**
  * (string) **currency_code**
  * (float) **tax_percent**
  * Price fields
    * (string) **price** - formatted price string
    * (float) **price_value** - float price value
    * (string) **tax_price** - formatted tax price string
    * (float) **tax_price_value** - float tax price value
    * (string) **price_without_tax** - formatted price without tax string
    * (float) **price_without_tax_value** - float price without tax value
    * (string) **price_with_tax** - formatted price with tax string
    * (float) **price_with_tax_value** - float price with tax value
  * Old price fields
    * (string) **old_price** - formatted old price string
    * (float) **old_price_value** - float old price value
    * (string) **tax_old_price** - formatted tax old price string
    * (float) **tax_old_price_value** - float tax old price value
    * (string) **old_price_without_tax** - formatted old price without tax string
    * (float) **old_price_without_tax_value** - float old price without tax value
    * (string) **old_price_with_tax** - formatted old price with tax string
    * (float) **old_price_with_tax_value** - float old price with tax value
  * Discount price fields
    * (string) **discount_price** - formatted discount price string
    * (float) **discount_price_value** - float discount price value
    * (string) **tax_discount_price** - formatted tax discount price string
    * (float) **tax_discount_price_value** - float tax discount price value
    * (string) **discount_price_without_tax** - formatted discount price without tax string
    * (float) **discount_price_without_tax_value** - float discount price without tax value
    * (string) **discount_price_with_tax** - formatted discount price with tax string
    * (float) **discount_price_with_tax_value** - float discount price with tax value
  * ([PriceContainer](https://github.com/lovata/oc-shopaholic-plugin/wiki/PriceContainer)) **price_data**

## Method List:

### setActiveCurrency($sActiveCurrencyCode)

Method set active currency by code
```php
echo $obShippingTYpeItem->setActiveCurrency('EUR')->price;
```

### getActiveCurrency()

Method returns active currency code
```php
echo $obShippingTYpeItem->getActiveCurrency();
```

### getProperty($sField)

Method returns value from property array
```php
echo $obShippingTYpeItem->getProperty('api_key');
```

### isAvailable($arData = [])

Method returns true, if shipping types are approved via restrictions.
```php
    $obShippingTypeItem->isAvailable(['state' => 'NY']);
```