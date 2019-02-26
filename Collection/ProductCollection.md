# ProductCollection class

The class allows to work with a cached list of products.

The ProductCollection class is extended from [ElementCollection](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementCollection) class.

The ProductCollection class returns arrays of  [ProductItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/ProductItem) class objects.

## Method List:
### sort($sSorting)

Method sorts the elements of a collection by $sSorting value.
Available sorting value:
  * 'no' - default value
  * 'price|asc'
  * 'price|desc'
  * 'new'
  * 'popularity|desc' (Available with "[Popularity for Shopaholic](http://octobercms.com/plugin/lovata-popularityshopaholic)" plugin).
  * 'rating|desc' (Available with "[Reviews for Shopaholic](http://octobercms.com/plugin/lovata-reviewsshopaholic)" plugin).
  * 'rating|asc' (Available with "[Reviews for Shopaholic](http://octobercms.com/plugin/lovata-reviewsshopaholic)" plugin).
```php
    $obList = ProductCollection::make([1,2,10,15])->sort('price|desc');
```

> You can apply sorting by price with using price type code. For example: 'price|desc|b2b', where b2b is code of price type.

### active()

Method applies a filter to the field "active" = true  for the elements of a collection
```php
    $obList = ProductCollection::make([1,2,10,15])->active();
```

### category($iCategoryID, $bWithChildren = false)
  * $iCategoryID - product category ID or array with ID of categories
  * $bWithChildren - flag, if == true, then method returns list of products for category with ID == $iCategoryID + products of children categories 

Method applies a filter by the category ID.
```php
    $obList = ProductCollection::make()->category(2);
```
```php
    $obList = ProductCollection::make()->category(2, true);
```
```php
    $obList = ProductCollection::make()->category([2, 5, 6]);
```
```php
    $obList = ProductCollection::make()->category([2, 5, 6], true);
```

### brand($iBrandID)
  * $iBrandID - product brand ID

Method applies a filter by the brand ID.
```php
    $obList = ProductCollection::make()->brand(2);
```

### promo($iPromoBlockID)
  * $iPromoBlockID - promo block ID

Method applies a filter by the promo block ID. The method uses **shopaholic.promo_block.get.product.list** event to extend the list of products.
```php
    $obList = ProductCollection::make()->promo(2);
```

### promoBlock($iPromoBlockID)
  * $iPromoBlockID - promo block ID

Method applies a filter by the promo block ID.
```php
    $obList = ProductCollection::make()->promoBlock(2);
```

### getOfferMinPrice($sPriceTypeCode = null)/getOfferMaxPrice($sPriceTypeCode = null)

Method returns object of [OfferItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/OfferItem) class with min/max price value
for product collection. Method returns only active offer.

```php
    $obList = ProductCollection::make()->active()->category(2);
    $obOfferMinPrice = $obList->getOfferMinPrice();
    $obOfferMaxPrice = $obList->getOfferMaxPrice();
```

## Plugin extension "Filter for shopaholic"

**[Filter for Shopaholic](http://octobercms.com/plugin/lovata-filtershopaholic)** plugin adds methods:

### filterByPrice($fStartPrice, $fStopPrice, $iPriceTypeID = null)

Method applies a filter by range of offer price from $fStartPrice to $fStopPrice.
If $fStartPrice has empty value, then method applies a filter by range of offer price from 0 to $fStopPrice.
If $fStopPrice has empty value, then method applies a filter by range of offer price from $fStartPrice.
If $fStopPrice and $fStartPrice has empty value, then method isn't  apply a filter by range of offer price.

```php
    $obList = ProductCollection::make([1,2,10,15])->filterByPrice(10, 15);
```

### filterByBrandList($arBrandIDList)
  * $arBrandIDList - array with brand ID

Method applies a filter by list of brands.
```php
    $obList = ProductCollection::make([1,2,10,15])->filterByBrandList([10, 15]);
```

### filterByDiscount()

Method applies a filter and returns product list with offers that have a discount.
```php
    $obList = ProductCollection::make([1,2,10,15])->filterByDiscount();
```

### filterByQuantity()

Method applies a filter and returns product list with offers that have a quantity value > 0.
```php
    $obList = ProductCollection::make([1,2,10,15])->filterByQuantity();
```

### filterByProperty($arFilterList, $obPropertyList, $obOfferList = null)
  * $arFilterList - array with filter values
  * $obPropertyList - object [FilterPropertyCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/FilterPropertyCollection)
  * $obOfferList - object [OfferCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/OfferCollection) - filtered offer collection. Only these offers will be involved in filtering of products.

Method works only with **[Properties for Shopaholic](http://octobercms.com/plugin/lovata-propertiesshopaholic)** plugin.
Method applies a filter by product or offer properties.

You needs to prepare array $arFilterList in format:
```php
    $arFilterList = [
        '12' => [ //Property ID
            'green', 'blue' //Array with values of properties for filtration
        ],
        15 => [
            10, 14 //Array with range of values (only for filter with type 'between')
        ],
    ];
```

You needs to get $obPropertyList object from current category item:
```php
    //Apply filter by product properties
    $obCategory = CategoryItem.make(10);
    $obPropertyList = $obCategory.product_filter_property;
    
    $obList = ProductCollection::make([1,2,10,15])->filterByProperty($arFilterList, $obPropertyList);
    
    //.....
    
    //Apply filter by offer properties
    $obCategory = CategoryItem.make(10);
    $obPropertyList = $obCategory.offer_filter_property;
    
    $obList = ProductCollection::make([1,2,10,15])->filterByProperty($arFilterList, $obPropertyList);
```

## Plugin extension "Search for shopaholic", "Sphinx for shopaholic"

**[Search for Shopaholic](http://octobercms.com/plugin/lovata-searchshopaholic)**, **[Sphinx for shopaholic](http://octobercms.com/plugin/lovata-sphinxshopaholic)** plugins adds method:

### search($sSearchString)
  * $sSearchString - search string

Method search elements by name, code, preview_text, description, search_synonym, search_content fields.
```php
    $obList = ProductCollection::make()->search('test search');
```

## Plugin extension "Tags for shopaholic"

**[Tags for Shopaholic](http://octobercms.com/plugin/lovata-tagsshopaholic)** plugin adds method:

### tag($iTagID)
  * $iTagID - tag ID

Method applies a filter by the tag ID.
```php
    $obList = ProductCollection::make()->tag(2);
```

## Plugin extension "Labels for shopaholic"

**[Labels for Shopaholic](http://octobercms.com/plugin/lovata-labelsshopaholic)** plugin adds method:

### label($iLabelID)
  * $iLabelID - label ID

Method applies a filter by the label ID.
```php
    $obList = ProductCollection::make()->label(2);
```

## Plugin extension "Compare for shopaholic"

**[Compare for Shopaholic](http://octobercms.com/plugin/lovata-compareshopaholic)** plugin adds method:

### compare()

Method returns the list of products added to the compare.
```php
    $obList = ProductCollection::make()->compare()->active();
```

## Plugin extension "Viewed products for shopaholic"

**[Viewed products for Shopaholic](http://octobercms.com/plugin/lovata-viewedproductsshopaholic)** plugin adds method:

### viewed()

Method returns the list of viewed products.
```php
    $obList = ProductCollection::make()->viewed()->active();
```

## Plugin extension "Wish list for shopaholic"

**[Wish list for Shopaholic](http://octobercms.com/plugin/lovata-wishlistshopaholic)** plugin adds method:

### wishList()

Method returns the list of products from user wish list.
```php
    $obList = ProductCollection::make()->wishList()->active();
```

## Plugin extension "Discounts for shopaholic"

**[Discounts for Shopaholic](http://octobercms.com/plugin/lovata-discountsshopaholic)** plugin adds method:

### discount($iDiscountID)
  * $iDiscountID - discount ID

Method applies a filter by the discount ID.
```php
    $obList = ProductCollection::make()->discount(2);
```

## Plugin extension "Coupons for shopaholic"

**[Coupons for Shopaholic](http://octobercms.com/plugin/lovata-couponsshopaholic)** plugin adds method:

### couponGroup($iCouponGroupID)
  * $iCouponGroupID - coupon group ID

Method applies a filter by the coupon group ID.
```php
    $obList = ProductCollection::make()->couponGroup(2);
```

## Plugin extension "Campaigns for shopaholic"

**[Campaigns for Shopaholic](http://octobercms.com/plugin/lovata-campaignsshopaholic)** plugin adds method:

### campaign($iCampaignID)
  * $iCampaignID - campaign ID

Method applies a filter by the campaign ID.
```php
    $obList = ProductCollection::make()->campaign(2);
```