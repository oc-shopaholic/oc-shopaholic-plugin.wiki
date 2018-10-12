# MakeOrder component

MakeOrder component is available in **[Orders for Shopaholic](http://octobercms.com/plugin/lovata-ordersshopaholic)** plugin.

The component allows to create orders.

**Component properties:**
  - Mode (Submit form/Ajax form)
  - Send flash message (only for Ajax mode)
  - Enable redirect
  - Choose page for redirect (the URL of the page will be passed to the order ID and order number)
  
**Usage:**
The component is used to process the order form.
To send an ajax request, you must use the **MakeOrder::onCreate** method.
You need to send the **'order'** object with the order data and the **'user'** object with the user data.
Acceptable order fields: **payment_method_id**, **shipping_type_id**, **shipping_price**, **property (array)**.
User data will be stored in the 'property' field of the order.
If the setting is enabled, a new user will be created or the order will be attached to the authorized user.

**Example 1 (Submit form).**

```html

[MakeOrder]
mode = "submit"
redirect_on = 1
redirect_page = "order_success"

[PaymentMethodList]

[ShippingTypeList]
==

{% set arError = MakeOrder.getErrorMessage %}
{% set arForm = MakeOrder.getOldFormData %}

<form href="{{ 'order'|page }}">
    <label for="field-email">Email</label>
    <input type="email" id="field-email" placeholder="Email" name="user[email]" value="{{ arForm.user.email }}">
    {% if arError.message is not empty and arError.field == 'email' %}
        <p>{{ arError.message }}</p>
    {% endif %}
    
    <label for="field-company-name">Company name</label>
    <input type="text" id="field-company-name" placeholder="My company" name="user[property][company_name]" value="{{ arForm.user.property.company_name }}">
    
    {% set obPaymentMethodList = PaymentMethodList.make().sort().active() %}
    {% if obPaymentMethodList.isNotEmpty() %}
        <div class="payment-method-list-wrapper">
            {% for obPaymentMethod in obPaymentMethodList %}
                <input type="radio" name="order[payment_method_id]" id="payment-{{ obPaymentMethod.id }}" value="{{ obPaymentMethod.id }}">
                <label for="payment-{{ obPaymentMethod.id }}">{{ obPaymentMethod.name }}</label>
            {% endfor %}
        </div>
    {% endif %}
    
    {% set obShippingTypeList = ShippingTypeList.make().sort().active() %}
    {% if obShippingTypeList.isNotEmpty() %}
        <div class="payment-method-list-wrapper">
            {% for obShippingType in obShippingTypeList %}
                <input type="radio" name="order[shipping_type_id]" id="payment-{{ obShippingType.id }}" value="{{ obShippingType.id }}">
                <label for="payment-{{ obShippingType.id }}">{{ obShippingType.name }}</label>
            {% endfor %}
        </div>
    {% endif %}
    
    <input type="hidden" name="order[shipping_price]" value="5.50">
    <button type="submit">Submit</button>
</form>
{% if arError.message is not empty %}
    <p>{{ arError.message }}</p>
{% endif %}

```

**Example 1 (Ajax request).**

```javascript

var data = {
    'order': {
        'payment_method_id': 1,
        'shipping_type_id': 2,
        'shipping_price': 10.5,
        'property': {
            'address': '...',
            'city': 'Minsk'
        }
    },
    'user': {
        'email': 'test@test.com',
        'name': 'Andrey'
    },
    'shipping_address': {
        'id': 10  //Address data of user with ID == 10 will be save in order
    },
    'billing_address': {
        //New billing address will be created for user.
        'country': 'Belarus',
        'address1': 'test 1',
        'address2': 'test 2'
    }
};

$.request('MakeOrder::onCreate', {
    'data': data
});

```

The MakeOrder.getOldFormData method returns the filled form fields, if the form was sent and an error occurred.
The MakeOrder.getErrorMessage method returns an error message if the form was sent and an error occurred.
```php
[
    'message' => 'Error message',
    'field'   => 'email',           //Field name, if there was a validation error
]
```

### Event "shopaholic.order.created"
You can add your logic after creating an order.
```php

Event::listen('shopaholic.order.created', function($obOrder) {
    ...
});
```

### Event "shopaholic.order.created.user.template.data"
You can add additional fields in the email template **(for users)**.
By default, the 'lovata.ordersshopaholic::mail.create_order_user' template is used.
To integrate with the Translate plugin, you need to create templates for languages with suffix = language code.
For example:
  * 'lovata.ordersshopaholic::mail.create_order_user' - for default language
  * 'lovata.ordersshopaholic::mail.create_order_user_ru' - for language with code 'ru'
```php

Event::listen('shopaholic.order.created.user.template.data', function($obOrder) {
    ...
    
    //Return array with addition fields
    return $arResult;
});
```

### Event "shopaholic.order.created.manager.template.data"
You can add additional fields in the email template **(for managers)**.
By default, the 'lovata.ordersshopaholic::mail.create_order_manager' template is used.
To integrate with the Translate plugin, you need to create templates for languages with suffix = language code.
For example:
  * 'lovata.ordersshopaholic::mail.create_order_manager' - for default language
  * 'lovata.ordersshopaholic::mail.create_order_manager_ru' - for language with code 'ru'
```php

Event::listen('shopaholic.order.created.manager.template.data', function($obOrder) {
    ...
    
    //Return array with addition fields
    return $arResult;
});
```

### **shopaholic.order.find_user_before_create**

The event can be used to search user by additional conditions. The event fires before creating an order through MakeOrder component.

For example:
```php
Event::listen(\Lovata\OrdersShopaholic\Classes\Processor\OrderProcessor::EVENT_ORDER_FIND_USER_BEFORE_CREATE, function($arUserData) {
    //$arUserData - array with user data from request
    ...
});
```

### **shopaholic.order.user_created**

The event is triggered after registering a new user before creating an order through MakeOrder component. The event can be used to send an email notifying that it was registered during the creation of an order.

For example:
```php
Event::listen(\Lovata\OrdersShopaholic\Classes\Processor\OrderProcessor::EVENT_ORDER_USER_CREATED, function($obUser) {
    //$obUser - user object
    ...
});
```

### **shopaholic.order.get_redirect_url**

The event can be used to generate the URL for redirecting the user after creating an order.

For example:
```php
Event::listen(\Lovata\OrdersShopaholic\Classes\Processor\OrderProcessor::EVENT_ORDER_GET_REDIRECT_URL, function($obOrder) {
    ...
});
```

### **shopaholic.order.update_data**

Event allows you to change order data before creating.

For example:
```php
Event::listen(\Lovata\OrdersShopaholic\Classes\Processor\OrderProcessor::EVENT_UPDATE_ORDER_DATA, function($arOrderData) {
    //$arOrderData - array with order data from request
    ...
});
```

### **shopaholic.order.before_create**

An event is fired before an order is created and allows you to block the creation of an order.

For example:
```php
Event::listen(\Lovata\OrdersShopaholic\Classes\Processor\OrderProcessor::EVENT_UPDATE_ORDER_BEFORE_CREATE, function($arOrderData, $obUser) {
    //$arOrderData - array with order data from request
    //$obUser - user object
    ...
    
    return false;
});
```

### **shopaholic.order.after_create**

An event is fired after an order was created.

For example:
```php
Event::listen(\Lovata\OrdersShopaholic\Classes\Processor\OrderProcessor::EVENT_UPDATE_ORDER_AFTER_CREATE, function($obOrder) {
    //$obOrderData - order object
    ...
});
```

### **shopaholic.order.get_shipping_price**

The event allows you to set your own value for shipping price before creating an order.

For example:
```php
Event::listen(\Lovata\OrdersShopaholic\Classes\Processor\OrderProcessor::EVENT_GET_SHIPPING_PRICE, function($arOrderData) {
    //$arOrderData - array with order data from request
    ...
    
    return 5.5;
});
```
