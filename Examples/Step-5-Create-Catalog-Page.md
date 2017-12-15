# Create catalog page with render list of products.

## Task - 1

Create catalog page. Render category name, list of products.

## Steps

1. Install [Toolbox](http://octobercms.com/plugin/lovata-toolbox) plugin.
2. Install [Shopaholic](http://octobercms.com/plugin/lovata-shopaholic) plugin.
3. Create your first category tree in backend.
![](http://images.lovata.com/octobercms/step_3_category_tree.jpg)
4. Activate your categories in backend.
5. Create products in backend (for example "Samsung Galaxy S9").
![](http://images.lovata.com/octobercms/step_2_product_form.jpg)
6. Activate your products in backend.
7. Attach your products to category (for example "Phones").
8. Create your first offer for the product (for example "Samsung Galaxy S9 Gold, 128Gb").
![](http://images.lovata.com/octobercms/step_2_offer_form.jpg)
9. Activate your first offer in backend.
10. Save your first product in backend.
11. Create new page "catalog".
```twig
title = "Catalog"
url = "/catalog/:main_category/:category"
is_hidden = 0

[CategoryPage MainCategoryPage]
slug = "{{ :main_category }}"
slug_required = 1

[CategoryPage]
slug = "{{ :category }}"
slug_required = 1

[ProductList]
sorting = "new"
==
```
We use the [CategoryPage](https://github.com/lovata/oc-shopaholic-plugin/wiki/CategoryPage) components to check the slug parameters in the URL display 404 page.
**:main_category** is slug of category of top level. **:category** is slug of child category.

12. We use the [CategoryPage](https://github.com/lovata/oc-shopaholic-plugin/wiki/CategoryPage) component
to get the [CategoryItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/CategoryItem) class object. Render category name.
```twig
{# Get category item #}
{% set obCategory = CategoryPage.get() %}

<h1>{{ obCategory.name }}</h1>
```
13. We use the [ProductList](https://github.com/lovata/oc-shopaholic-plugin/wiki/ProductList) component
to get the [ProductCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/ProductCollection) class object. Render product list.
```twig
{# Get category item #}
{% set obCategory = CategoryPage.get() %}

<h1>{{ obCategory.name }}</h1>

{# Apply sorting, filter by "active" flag, filter by category ID #}
{% set obProductList = ProductList.make().sort(ProductList.getSorting()).active().category(obCategory.id) %}

{# Let's check that the list of products is not empty #}
{% if obProductList.isNotEmpty() %}
    <div class="product-list-wrapper">
    
        {# Render product list #}
        {% for obProduct in obProductList %}
            <div data-id="{{ obProduct.id }}">
                <h1>{{ obProduct.name }}</h1>
                {% if obProduct.preview_image is not empty %}
                    <img src="{{ obProduct.preview_image.path }}" title="{{ obProduct.preview_image.title }}" alt="{{ obProduct.preview_image.description }}">
                {% endif %}
                <div>{{ obProduct.preview_text }}</div>
            </div>
        {% endfor %}
    </div>
{% endif %}
```
14. Go to the URL "/catalog/mobile/phones"

As a result, you should see:

![](http://images.lovata.com/octobercms/step_5_result_1.jpg)