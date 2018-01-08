# TagPage component

TagPage component is available in **[Tags for Shopaholic](http://octobercms.com/plugin/lovata-tagsshopaholic)** plugin.

The component allows to work with [TagItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/TagItem) class objects.

The TagPage class is extended from [ElementPage](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementPage) class.

Usage example:
```twig
[TagPage]
slug = "{{ :slug }}"
==

{# Get tag item #}
{% set obTag = TagPage.get() %}
<div data-id="{{ obTag.id }}">
    <h1>{{ obTag.name }}</h1>
    {% if obTag.preview_image is not empty %}
        <img src="{{ obTag.preview_image.path }}" title="{{ obTag.preview_image.title }}" alt="{{ obTag.preview_image.description }}">
    {% endif %}
    <div>{{ obTag.description|raw }}</div>
</div>
```