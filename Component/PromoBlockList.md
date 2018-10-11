# PromoBlockList component

The component allows to work with [PromoBlockCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/PromoBlockCollection) class objects. Component apply sorting of collection with default value or request value with key **sort**.
You can set default sorting in component settings.

## Method list

### make($arElementIDList = null)
**Example: render of promo block list**

Get collection of promo block, apply sorting, filter by flag "active".
```twig

{% set obPromoBlockList = PromoBlockList.make().sort(PromoBlockList.getSorting()).active() %}
{% if obPromoBlockList.isNotEmpty() %}
    <div class="promo-block-list-wrapper">
        {% for obPromoBlock in obPromoBlockList %}
            <div data-id="{{ obPromoBlock.id }}">
                <h1>{{ obPromoBlock.name }}</h1>
                {% if obPromoBlock.preview_image is not empty %}
                    <img src="{{ obPromoBlock.preview_image.path }}" title="{{ obPromoBlock.preview_image.title }}" alt="{{ obPromoBlock.preview_image.description }}">
                {% endif %}
                <div>{{ obPromoBlock.preview_text }}</div>
            </div>
        {% endfor %}
    </div>
{% endif %}
```

Get collection of promo blocks, apply filter by flag "active" + [Pagination](https://github.com/lovata/oc-toolbox-plugin/wiki/Components#pagination) component.
```twig

{# Get promo block collection #}
{% set obPromoBlockList = PromoBlockList.make().sort(PromoBlockList.getSorting()).active() %}

{# Get array with pagination buttons #}
{% set iPage = Pagination.getPageFromRequest() %}
{% set arPaginationList = Pagination.get(iPage, obPromoBlockList.count()) %}

{# Apply pagination to promo block collection and get array with promo block items #}
{% set arPromoBlockList = obPromoBlockList.page(iPage, Pagination.getCountPerPage()) %}

{% if arPromoBlockList is not empty %}

    {# Render promo block list #}
    <div class="promo-block-list-wrapper">
        {% for obPromoBlock in obPromoBlockList %}
            <div data-id="{{ obPromoBlock.id }}">
                <h1>{{ obPromoBlock.name }}</h1>
                {% if obPromoBlock.preview_image is not empty %}
                    <img src="{{ obPromoBlock.preview_image.path }}" title="{{ obPromoBlock.preview_image.title }}" alt="{{ obPromoBlock.preview_image.description }}">
                {% endif %}
                <div>{{ obPromoBlock.preview_text }}</div>
            </div>
        {% endfor %}
    </div>
    
    {# Render pagination buttons #}
    {% if arPaginationList is not empty %}
        {% for arPagination in arPaginationList %}
            <a href="/{{ arPagination.value }}" class="{{ arPagination.class }}">{{ arPagination.name }}</a>
        {% endfor %}
    {% endif %}
{% endif %}
```

### getSorting()
Get active sorting key value.

### onAjaxRequest()
Empty method for ajax request.