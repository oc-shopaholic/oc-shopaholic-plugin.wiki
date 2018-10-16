# UserAddress component

UserAddress component is available in **[Orders for Shopaholic](http://octobercms.com/plugin/lovata-ordersshopaholic)** plugin.

The component allows to create/update/remove user addresses.

## Method list

### onAdd()

Method creates new user address.
**Example:**

```javascript
$('form').request('UserAddress::onAdd');
```

### onUpdate()

Method updates user address.
**Example:**

```javascript

//Prepare object with address data
var data = {
    'id': 10,
    'address1': 'test'
};

//Send ajax request
$.request('UserAddress::onUpdate', {
    'data': data
});
```

### onUpdateList()

Method syncs user address list.
**Example:**

```javascript

//Prepare object with address data
var data = [
      {'id': 10, 'address1': 'test1'},
      {'id': 12, 'address1': 'test2'}
];

//Send ajax request
$.request('UserAddress::onUpdateList', {
    'data': data
});
```

### onRemove()

Method removes user address.
**Example:**

```javascript
var data = {
    'id': 10
};

$.request('UserAddress::onRemove', {
    'data': data
});
```
```javascript
var data = {
    'id': [2, 10]
};

$.request('UserAddress::onRemove', {
    'data': data
});
```

### onClear()

Method removes all user addresses.
**Example:**

```javascript
$.request('UserAddress::onClear');
```