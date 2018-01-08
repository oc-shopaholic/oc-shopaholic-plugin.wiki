# TagData component

TagData component is available in **[Tags for Shopaholic](http://octobercms.com/plugin/lovata-tagsshopaholic)** plugin.

The component allows to work with [TagItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/TagItem) class objects.

The TagData class is extended from [ElementData](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementData) class.

Usage example:
```twig

{# Get tag item with ID = 10 #}
{% set obTag = TagData.get(10) %}
{% if obTag.isNotEmpty() %}
    <div data-id="{{ obTag.id }}">
        <h1>{{ obTag.name }}</h1>
        {% if obTag.preview_image is not empty %}
            <img src="{{ obTag.preview_image.path }}" title="{{ obTag.preview_image.title }}" alt="{{ obTag.preview_image.description }}">
        {% endif %}
        <div>{{ obTag.description|raw }}</div>
    </div>
{% endif %}
```

