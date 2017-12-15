# Create category page with render list of child categories.

## Task - 1

Create category tree in backend. Create category page. Render category name, preview image, description, list of child categories.

##Steps

1. Install [Toolbox](http://octobercms.com/plugin/lovata-toolbox) plugin.
2. Install [Shopaholic](http://octobercms.com/plugin/lovata-shopaholic) plugin.
3. Create your first category tree in backend.
![](http://images.lovata.com/octobercms/step_3_category_tree.jpg)
4. Activate your categories in backend.
5. Create new page "category".
    ```twig
    title = "Category"
    url = "/category/:slug"
    is_hidden = 0
    
    [CategoryPage]
    slug = "{{ :slug }}"
    slug_required = 1
    ==
    ```
6. We use the [CategoryPage](https://github.com/lovata/oc-shopaholic-plugin/wiki/CategoryPage) component
to get the [CategoryItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/CategoryItem) class object. Render category name, preview image, description, list of child categories.
    ```twig
    {# Get category item #}
    {% set obCategory = CategoryPage.get() %}

    <div data-id="{{ obCategory.id }}">
        <h1>{{ obCategory.name }}</h1>
        {% if obCategory.preview_image is not empty %}
            <img src="{{ obCategory.preview_image.getThumb(100, 100) }}" title="{{ obCategory.preview_image.title }}" alt="{{ obCategory.preview_image.description }}">
        {% endif %}
        <div>{{ obCategory.description|raw }}</div>
     
        {# Let's check that the list of child categories is not empty #}
        {% if obCategory.children.isNotEmpty() %}
            <ul>
                {% for obChildCategory in obCategory.children %}
                   <li>{{ obChildCategory.name }}</li>
                {% endfor %}
            </ul>
        {% endif%}
    </div>
    ```
7. Go to the URL "/category/mobile"

As a result, you should see:

![](http://images.lovata.com/octobercms/step_4_result_1.jpg)

## Task - 2

Add a check to render categories with active products

1. Create products in backend (for example "Samsung Galaxy S9").
![](http://images.lovata.com/octobercms/step_2_product_form.jpg)
2. Activate your products in backend.
3. Attach your products to category (for example "Phones").
4. Create your first offer for the product (for example "Samsung Galaxy S9 Gold, 128Gb").
![](http://images.lovata.com/octobercms/step_2_offer_form.jpg)
5. Activate your first offer in backend.
6. Save your first product in backend.
7. Add a check to render categories with active products
    ```twig
    {# Add condition for child category if obChildCategory.product_count > 0 #}
    {% for obChildCategory in obCategory.children if obChildCategory.product_count > 0 %}
       ...
    {% endfor%}
    ```
      
As a result, you should see the category tree with active products.

![](http://images.lovata.com/octobercms/step_3_result_2.jpg)

**Full page code**
```twig
title = "Category"
url = "/category/:slug"
is_hidden = 0

[CategoryPage]
slug = "{{ :slug }}"
slug_required = 1
==
{% set obCategory = CategoryPage.get() %}

<div data-id="{{ obCategory.id }}">
    <h1>{{ obCategory.name }}</h1>
    {% if obCategory.preview_image is not empty %}
        <img src="{{ obCategory.preview_image.getThumb(100, 100) }}" title="{{ obCategory.preview_image.title }}" alt="{{ obCategory.preview_image.description }}">
    {% endif %}
    <div>{{ obCategory.description|raw }}</div>

    {% if obCategory.children.isNotEmpty() %}
        <ul>
            {% for obChildCategory in obCategory.children if obChildCategory.product_count > 0 %}
                <li>{{ obChildCategory.name }}</li>
            {% endfor %}
        </ul>
    {% endif%}
</div>
```