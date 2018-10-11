# PromoBlockData component

The component allows to work with [PromoBlockItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/PromoBlockItem) class objects.

The PromoBlockData class is extended from [ElementData](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementData) class.

Usage example:
```twig

{# Get promo block item with ID = 10 #}
{% set obPromoBlock = PromoBlockData.get(10) %}
{% if obPromoBlock.isNotEmpty() %}
    <div data-id="{{ obPromoBlock.id }}">
        <h1>{{ obPromoBlock.name }}</h1>
        {% if obPromoBlock.preview_image is not empty %}
            <img src="{{ obPromoBlock.preview_image.path }}" title="{{ obPromoBlock.preview_image.title }}" alt="{{ obPromoBlock.preview_image.description }}">
        {% endif %}
        <span>Category: {{ obPromoBlock.category.name }}</span>
        <span>Brand: {{ obPromoBlock.brand.name }}</span>
        <span>Brand: {{ obPromoBlock.brand.name }}</span>
        {% set obOffer = obPromoBlock.offer.first() %}
        {% if obOffer.isNotEmpty()%}  
            <span>Price: {{ obOffer.price }} {{ obOffer.currency }}</span>
        {% endif %}
        <div>{{ obPromoBlock.description|raw }}</div>
    </div>
{% endif %}
```