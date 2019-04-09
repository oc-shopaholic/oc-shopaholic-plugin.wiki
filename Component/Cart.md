# Cart component

Cart component is available in **[Orders for Shopaholic](http://octobercms.com/plugin/lovata-ordersshopaholic)** plugin.

The component allows to work with [CartPositionCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/CartPositionCollection) class objects.

## Method list

### onAdd()

Method adds offers to cart.
**Example:**

```javascript

//Prepare object with offers
var data = {
    'cart': [
        {'offer_id': 2, 'quantity': 4, 'property': {'double_cheese': true}},
        {'offer_id': 5, 'quantity': 1, 'property': {'double_cheese': false}},
        {'offer_id': 10, 'quantity': 1, 'property': {'double_cheese': true}}
    ],
    'shipping_type_id': 4
};

//Send ajax request and update cart items
$.request('Cart::onAdd', {
    'data': data,
    'update': {'cart-items': '.cart-item-wrapper'}
});
```

### onUpdate()

Method updates quantity of offers in cart.
**Example:**

```javascript

//Prepare object with offers
var data = {
    'cart': [
        {'offer_id': 2, 'quantity': 4},
        {'offer_id': 5, 'quantity': 1},
        {'offer_id': 10, 'quantity': 1}
    ],
    'shipping_type_id': 4
};

//Send ajax request and update cart items
$.request('Cart::onUpdate', {
    'data': data,
    'update': {'cart-items': '.cart-item-wrapper'}
});
```

### onRemove()

Method removes offers from cart.
**Example:**

```javascript

//Prepare array with offers ID
var data = {
    'cart': [2,10],
    'shipping_type_id': 4
};

//Send ajax request and update cart items
$.request('Cart::onRemove', {
    'data': data,
    'update': {'cart-items': '.cart-item-wrapper'}
});
```

### onRestore()

Method restores cart positions by ID.
**Example:**

```javascript

//Prepare array with cart position ID
var data = {
    'cart': [2,10],
    'shipping_type_id': 4
};

//Send ajax request and update cart items
$.request('Cart::onRestore', {
    'data': data,
    'update': {'cart-items': '.cart-item-wrapper'}
});
```

### onClear()

Method removes all offers from cart.
**Example:**

```javascript

//Send ajax request and update cart items
$.request('Cart::onClear', {
    'data': data,
    'update': {'cart-items': '.cart-item-wrapper'}
});
```

### onSaveData()

Method save data in cart object. For example, for the checkout page, divided into steps.
```javascript

//Prepare array with position ID
var data = {
    'user': {'email': 'test@test.com'},
    'property': {'comment': 'User comment ...'},
    'billing_address': {...},
    'shipping_address': {...},
    'shipping_type_id': 2,
    'payment_method_id': 3
};

//Send ajax request and update cart items
$.request('Cart::onSaveData', {
    'data': data
});
```

### get($obShippingType = null)

Method returns [CartPositionCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/CartPositionCollection) class object.
You can pass active sipping type object to the method to get the total cost of the order with shipping price.
**Example:**

```twig

{% set obCartPositionList = Cart.get() %}
{% if obCartPositionList.isNotEmpty() %}
    {% for obCartPosition in obCartPositionList %}
        {% set obOffer = obCartPosition.offer %}
        <div>Name: {{ obOffer.product.name }}</div>
        <div>Quantity: <input type="number" value="{{ obCartPosition.quantity }}"></div>
        <div>Price: {{ obOffer.price }} {{ obOffer.currency }}</div>
        <div>Total price: {{ obCartPosition.price }} {{ obCartPosition.currency }}</div>
    {% endfor %}
    
    <div>Total price: {{ obCartPositionList.getTotalPrice() }} {{ obCartPositionList.getCurrency() }}</div>
{% else %}
 <div>Cart is empty</div>
{% endif %}
```

### onSetShippingType()

Method allows you to send ajax request with ID of active shipping type and get updated cart data

```javascript

//Send ajax request and update cart data
$.request('Cart::onSetShippingType', {
    'data': {'shipping_type_id': iActiveShippingTypeID},
    success: function(response) {
        updateCart(response);
    }
});
```

### getTotalPrice()

Method returns formatted total price string (**"1 450,95"**)
```twig
{{ Cart.getTotalPrice() }}
```

### getTotalPriceValue()

Method returns float total price value (**1450.95**)
```twig
{{ Cart.getTotalPriceValue() }}
```

### getOldTotalPrice()

Method returns formatted total price string without discounts (**"1 650,95"**)
```twig
{{ Cart.getOldTotalPrice() }}
```

### getOldTotalPriceValue()

Method returns float total price value without discounts (**1650.95**)
```twig
{{ Cart.getOldTotalPriceValue() }}
```

### getDiscountTotalPrice()

Method returns formatted discount price string (**"200,00"**)
```twig
{{ Cart.getDiscountTotalPrice() }}
```

### getDiscountTotalPriceValue()

Method returns float discount price value (**200**)
```twig
{{ Cart.getDiscountTotalPriceValue() }}
```

### getTotalPriceData()

Method returns [PriceContainer](https://github.com/lovata/oc-shopaholic-plugin/wiki/PriceContainer) class object.

### getCurrency()

Method returns currency value from settings
```twig
{{ Cart.getCurrency() }}
```

## Plugin extension "Coupons for shopaholic"

**[Coupons for Shopaholic](https://github.com/lovata/oc-shopaholic-plugin/wiki/CouponsForShopaholic)** plugin adds methods:

### onAddCoupon()

Method attach coupon to cart.
**Example:**

```javascript
$.request('Cart::onAddCoupon', {
    'data': {'coupon': 'XXYY-XXZZ-YYZZ'}
});
```

### onRemoveCoupon()

Method detach coupon from cart.
**Example:**

```javascript
$.request('Cart::onRemoveCoupon', {
    'data': {'coupon': 'XXYY-XXZZ-YYZZ'}
});
```

### onClearCouponList()

Method remove all attached coupons from cart.
**Example:**

```javascript
$.request('Cart::onClearCouponList');
```

### getAppliedCouponList()

Method returns collection of applied coupons

**[Campaigns for Shopaholic](https://github.com/lovata/oc-shopaholic-plugin/wiki/CampaignsForShopaholic)** plugin adds method:

### getAppliedCampaignList()

Method returns collection of applied campaigns
