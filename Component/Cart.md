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
    ]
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
    ]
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
    'cart': [2,10]
};

//Send ajax request and update cart items
$.request('Cart::onRemove', {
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

### get()

Method returns [CartPositionCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/CartPositionCollection) class object.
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