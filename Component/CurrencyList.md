# CurrencyList component

The component allows to work with [CurrencyCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/CurrencyCollection) class objects.

## Method list

### make($arElementIDList = null)
**Example: render currency list**

Get collection of currencies, apply sorting + filter by flag "active"
```twig

{% set obCurrencyList = CurrencyList.make().sort().active() %}
{% if obCurrencyList.isNotEmpty() %}
    <ul class="currency-list-wrapper">
        {% for obCurrency in obCurrencyList %}
            <li data-code="{{ obCurrency.code }}">{{ obCurrency.symbol }}</li>
        {% endfor %}
    </ul>
{% endif %}
```

### switch($sCurrencyCode = null)

Method switches active currency.

### onSwitch()

Method switches active currency.
```javascript
$.request('CurrencyList::onSwitch', {
  data: {currency: 'EUR'}
});
```