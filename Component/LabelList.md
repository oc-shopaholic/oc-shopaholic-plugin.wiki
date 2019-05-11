# LabelList component

The component allows to work with [LabelCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/LabelCollection) class objects.

## Method list

### make($arElementIDList = null)
**Example: render label list**

Get collection of labels, apply sorting + filter by flag "active"
```twig

{% set obLabelList = LabelList.make().sort().active() %}
{% if obLabelList.isNotEmpty() %}
    <div class="label-list-wrapper">
        {% for obLabel in obLabelList %}
            <div data-id="{{ obLabel.id }}">
                <span>{{ obLabel.name }}</span>
            </div>
        {% endfor %}
    </div>
{% endif %}
```