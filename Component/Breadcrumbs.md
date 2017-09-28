# Breadcrumbs component

The component helps to render catalog breadcrumbs.

## Method list

### getByCategoryID($iCategoryID)
**Example: render ob breadcrumbs for category page**

The method helps to render breadcrumbs list of category page.
The method returns with breadcrumbs items (field list: id, name, slug, active).
```twig
[CatalogBreadcrumbs]

[CategoryPage]
==

{% set obCategory = CategoryPage.get() %}
{% set arBreadcrumbs = CatalogBreadcrumbs.getByCategoryID(obCategory.id) %}
{% if arBreadcrumbs is not empty %}
    <ul>
        {% for arItem in arBreadcrumbs %}
            <li data-id="{{ arItem.id }}" class="{% if arItem.active %} _active {% endif %}">
                {{ arItem.name }}
            </li>
        {% endfor %}
    </ul>
{% endif %}
```

### getByProductID($iProductID)
**Example: render ob breadcrumbs for product page**

The method helps to render breadcrumbs list of product page.
The method returns array with breadcrumbs items (field list: id, name, slug, active).
Result array has product data and category list.
```twig
[CatalogBreadcrumbs]

[ProductPage]
==

{% set obProduct = ProductPage.get() %}
{% set arBreadcrumbs = CatalogBreadcrumbs.getByProductID(obProduct.id) %}
{% if arBreadcrumbs is not empty %}
    <ul>
        {% for arItem in arBreadcrumbs %}
            <li data-id="{{ arItem.id }}" class="{% if arItem.active %} _active {% endif %}">
                {{ arItem.name }}
            </li>
        {% endfor %}
    </ul>
{% endif %}
```