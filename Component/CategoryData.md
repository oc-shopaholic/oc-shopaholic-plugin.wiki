# CategoryData component

The component allows to work with [CategoryItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/CategoryItem) class objects.

The CategoryData class is extended from [ElementData](https://github.com/lovata/oc-toolbox-plugin/wiki/ElementData) class.

Usage example:
```twig

{# Get category item with ID = 10 #}
{% set obCategory = CategoryData.get(10) %}
{% if obCategory.isNotEmpty() %}
    <div data-id="{{ obCategory.id }}">
        <h1>{{ obCategory.name }}</h1>
        {% if obCategory.preview_image is not empty %}
            <img src="{{ obCategory.preview_image.path }}" title="{{ obCategory.preview_image.title }}" alt="{{ obCategory.preview_image.description }}">
        {% endif %}
        <div>{{ obCategory.description|raw }}</div>
        {% if obCategory.children.isNotEmpty() %}
            <ul>
                {% for obChildCategory in obCategory.children %}
                    <li>{{ obChildCategory.name }}</li>
                {% endfor %}
            </ul>
        {% endif %}
    </div>
{% endif %}
```