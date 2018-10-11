# PromoBlockPage component

The component allows to work with [PromoBlockItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/PromoBlockItem) class objects.

The PromoBlockPage class is extended from [ElementPage](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementPage) class.

Usage example:
```twig
[PromoBlockPage]
slug = "{{ :slug }}"
==

{# Get promo block item #}
{% set obPromoBlock = PromoBlockPage.get() %}
<div data-id="{{ obPromoBlock.id }}">
    <h1>{{ obPromoBlock.name }}</h1>
    {% if obPromoBlock.preview_image is not empty %}
        <img src="{{ obPromoBlock.preview_image.path }}" title="{{ obPromoBlock.preview_image.title }}" alt="{{ obPromoBlock.preview_image.description }}">
    {% endif %}
    <div>{{ obPromoBlock.description|raw }}</div>
</div>
```