# BrandData component

The component allows to work with [BrandItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/BrandItem) class objects.

The BrandData class is extended from [ElementData](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementData) class.

Usage example:
```twig

{# Get brand item with ID = 10 #}
{% set obBrand = BrandData.get(10) %}
{% if obBrand.isNotEmpty() %}
    <div data-id="{{ obBrand.id }}">
        <h1>{{ obBrand.name }}</h1>
        {% if obBrand.preview_image is not empty %}
            <img src="{{ obBrand.preview_image.path }}" title="{{ obBrand.preview_image.title }}" alt="{{ obBrand.preview_image.description }}">
        {% endif %}
        <div>{{ obBrand.description|raw }}</div>
    </div>
{% endif %}
```

