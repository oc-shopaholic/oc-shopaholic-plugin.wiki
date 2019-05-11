# LabelPage component

The component allows to work with [LabelItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/LabelItem) class objects.

The LabelPage class is extended from [ElementPage](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementPage) class.

Usage example:
```twig
[LabelPage]
slug = "{{ :slug }}"
==

{# Get label item #}
{% set obLabel = LabelPage.get() %}
<div data-id="{{ obLabel.id }}">
    <h1>{{ obLabel.name }}</h1>
</div>
```