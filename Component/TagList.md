# TagList component

TagList component is available in **[Tags for Shopaholic](http://octobercms.com/plugin/lovata-tagsshopaholic)** plugin.

The component allows to work with [TagCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/TagCollection) class objects.

## Method list

### make($arElementIDList = null)
**Example: render tag list**

Get collection of tags, apply sorting + filter by flag "active" + filter by category ID
```twig
{% obCategory = CategoryPage.get() %}

{% set obTagList = TagList.make().sort().active().category(obCategory.id) %}
{% if obTagList.isNotEmpty() %}
    <div class="tag-list-wrapper">
        {% for obTag in obTagList %}
            <div data-id="{{ obTag.id }}">
                <h1>{{ obTag.name }}</h1>
                {% if obTag.preview_image is not empty %}
                    <img src="{{ obTag.preview_image.path }}" title="{{ obTag.preview_image.title }}" alt="{{ obTag.preview_image.description }}">
                {% endif %}
                <div>{{ obTag.preview_text }}</div>
            </div>
        {% endfor %}
    </div>
{% endif %}
```