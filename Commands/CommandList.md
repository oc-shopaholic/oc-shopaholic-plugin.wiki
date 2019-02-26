# Artisan command list

## **[Shopaholic](http://octobercms.com/plugin/lovata-shopaholic)** plugin

### **shopaholic:check.table.integrity**

Command runs migrations that affect integrity of  database.
```bash
php artisan shopaholic:check.table.integrity
```

## **[Orders for Shopaholic](http://octobercms.com/plugin/lovata-ordersshopaholic)** plugin

### **shopaholic:order.send_manager_notification**
The command can be used to automatically send email notifications to order managers.
```bash
php artisan shopaholic:order.send_manager_notification
```

## **[Discounts for Shopaholic](http://octobercms.com/plugin/lovata-discountsshopaholic)** plugin

### **shopaholic:discount.update_catalog_price**
The command can be used to automatically update of catalog prices (removes old discounts, sets new discounts)
```bash
php artisan shopaholic:discount.update_catalog_price
```