# Changelog

## Updates for July 11, 2018

### [Properties for Shopaholic](https://github.com/lovata/oc-shopaholic-plugin/wiki/PropertiesForShopaholic) plugin.

Release version **1.3.0**
  * Logic for storing values of products properties has been changed. Empty property values are not stored in database. Changed database structure.
  * Add RelationSet model.
  * Now to display properties of products in backend you need:
    * Attach properties to property set
    * Attach property set to category
    * Attach product to category
  * Remove relation between Category model and Property model.
  * Add relation between Category model and PropertySet model.
  * Add relation between Property model and PropertySet model.
  * Remove propertyHasValue(), notEmpty(), unique() methods from [PropertyValueCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/PropertyValueCollection) class.
  * Add PropertySetCollection, PropertySetItem classes.
  * Add code(), getByCode() methods to [PropertyCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/PropertyCollection) class.

### [Filter for Shopaholic](https://github.com/lovata/oc-shopaholic-plugin/wiki/FilterForShopaholic) plugin.

Release version **1.2.0**
  * Improve performance.
  * Adding [FilterPanel](https://github.com/lovata/oc-shopaholic-plugin/wiki/FilterPanel) component.
Component allows you to render of custom filter panel for different site pages. For example: search results page, brand page with product list, etc.
  * Added ability to create filter panel with mutually exclusive values of properties. To do this, you can use the isDisabled () method of [PropertyValueItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/PropertyValueItem).
  * **getFilterType()**, **getFilterName()** methods are deprecated in [FilterPropertyCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/FilterPropertyCollection) class.
  * **filter_type**, **filter_name** fields are available in [PropertyItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/PropertyItem) class object.

## Updates for June 25, 2018
  
### **Shopaholic** plugin.

Release version **1.11.1**
  * Adding "field.additional_category" value to lang files.
  * Fixed displaying "additional categories" field only for update/preview forms.

## Updates for June 25, 2018
  
### **Shopaholic** plugin.

Release version **1.11.0**
  * Adding getPageUrl() method to [ProductItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/ProductItem#getpageurlspagecode--product),
[BrandItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/BrandItem#getpageurlspagecode--brand) classes.

## Updates for June 22, 2018
  
### **Shopaholic** plugin.

Release version **1.10.0**
  * Adding additional "BelongsToMany" relation between Category and Product models.
Now you can use "BelongsTo" relation between Category and Product models, how main category of product.
And you can use additional "BelongsToMany" relation between Category and Product models that get you ability to render products in different categories.
  * Improved category() method of [ProductCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/ProductCollection) class.
  * You can get products of child categories, for this you need to pass in category() method ID of parent category + flag = true. For example:
  ```php
  $obList = ProductCollection::make()->category(2, true);
  ```
  * You can get products for list of categories, for this you need to pass in category() method array with ID of categories. For example:
  ```php
  $obList = ProductCollection::make()->category([2,5,6]);
  ```

## Updates for June 21, 2018

### [Accessories for Shopaholic](https://github.com/lovata/oc-shopaholic-plugin/wiki/AccessoriesForShopaholic) plugin.

Release version **1.1.0**
  * Add AccessoryListStore class. Refactoring ProductModelHandler class. **Requires Toolbox plugin version 1.10.0 and later**.
  
### [Filter for Shopaholic](https://github.com/lovata/oc-shopaholic-plugin/wiki/FilterForShopaholic) plugin.

Release version **1.1.0**
  * Add FilterByDiscountStore, FilterByPropertyStore, FilterByQuantityStore classes. **Requires Toolbox plugin version 1.10.0 and later**.
  
### [Omnipay for Shopaholic](https://github.com/lovata/oc-shopaholic-plugin/wiki/OmnipayForShopaholic) plugin.

Release version **1.1.0**
  * Update logic for price field of Order model. **Requires Toolbox plugin version 1.10.0 and later**.
  
### [Orders for Shopaholic](https://github.com/lovata/oc-shopaholic-plugin/wiki/OrdersForShopaholic) plugin.

Release version **1.6.0**
  * Add classes: [OrderCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/OrderCollection),
[OrderPositionCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/OrderPositionCollection),
[StatusCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/StatusCollection),
[OrderItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/OrderItem),
[OrderPositionItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/OrderPositionItem),
[StatusItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/StatusItem).
  * Add [StatusList](https://github.com/lovata/oc-shopaholic-plugin/wiki/StatusTypeList) component.
  * Adding the ability to **create cart positions with custom properties** (Fox example: {'double_cheese': true}).
  * Adding the ability to **create custom properties for order positions** (Fox example: comment).
  * Adding the ability to **attach users with orders**.
  * Adding the ability to **create/update order positions in backend**.
  * Add filter order list (backend) by payment method, shipping type, created_at/update_at fields.
  * Add "hasMany" relation in User model with Order model.
  * Add "user_list" property in User model. Add "order" in UserItem class.
  * Refactoring CartProcessor, OrderProcessor classes.
  * Rename classes: CartElementCollection => [CartPositionCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/CartPositionCollection), CartElementItem => [CartPositionItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/CartPositionItem).
  * **Requires Toolbox plugin version 1.10.0 and later.**
  
### [Popularity for Shopaholic](https://github.com/lovata/oc-shopaholic-plugin/wiki/PopularityForShopaholic) plugin.

Release version **1.1.0**
  * Refactoring *Event classes. **Requires Toolbox plugin version 1.10.0 and later and "Order for Shopaholic" plugin version 1.6.0 and later**.
  
### [Properties for Shopaholic](https://github.com/lovata/oc-shopaholic-plugin/wiki/PropertiesForShopaholic) plugin.

Release version **1.2.0**
  * Refactoring *Event, *Model, *Item, *Collection classes. **Requires Toolbox plugin version 1.10.0 and later**.
  
### [Related products for Shopaholic](https://github.com/lovata/oc-shopaholic-plugin/wiki/RelatedProductsForShopaholic) plugin.

Release version **1.1.0**
  * Add RelatedProductListStore class. Refactoring ProductModelHandler class. **Requires Toolbox plugin version 1.10.0 and later**.
  
### [Reviews for Shopaholic](https://github.com/lovata/oc-shopaholic-plugin/wiki/ReviewsForShopaholic) plugin.

Release version **1.3.0**
  * Add new store classes. Refactoring *Store, *Item, *Collection classes. **Requires Toolbox plugin version 1.10.0 and later**.
  
### **Shopaholic** plugin.

Release version **1.9.0**
  * Add PriceHelperTrait, TraitCached in models.
  * Add active() method to [CategoryCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/CategoryCollection) class.
  * Move PriceHelper class from Shopaholic plugin to Toolbox plugin.
  * Add new store classes.
  * Refactoring *Store, *Item, *Collection classes.
  * **Requires Toolbox plugin version 1.10.0 and later**.