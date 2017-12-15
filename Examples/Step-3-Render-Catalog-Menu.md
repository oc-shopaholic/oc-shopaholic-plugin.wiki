# Step-2: Render the catalog menu using the category tree.

## Task - 1

Create category tree in backend. Render the catalog menu using the category tree.

## Steps

  1. Install [Toolbox](http://octobercms.com/plugin/lovata-toolbox) plugin.
  2. Install [Shopaholic](http://octobercms.com/plugin/lovata-shopaholic) plugin.
  3. Create your first category tree in backend.
![](http://images.lovata.com/octobercms/step_3_category_tree.jpg)
  4. Activate your categories in backend.
  5. Add a [CategoryList](https://github.com/lovata/oc-shopaholic-plugin/wiki/CategoryList) component to any page or layout of your project.
        ```twig
        title = "Index"
        url = "/"
        is_hidden = 0
        
        [CategoryList]
        ==
        ```
  6. We use the [CategoryList](https://github.com/lovata/oc-shopaholic-plugin/wiki/CategoryList) component
to get the [CategoryCollection](https://github.com/lovata/oc-shopaholic-plugin/wiki/CategoryCollection) class object. Render category tree.
      ```twig
          {# Get CategoryCollection class object. Call tree() method to get category tree #}
          {% set obCategoryList = CategoryList.make().tree() %}
     
          {# Let's check that the list of categories is not empty #}
          {% if obCategoryList.isNotEmpty() %}
              <ul class="category-menu-wrapper">
                  
                  {# Render top level of category tree #}
                  {% for obCategory in obCategoryList %}
                      <li data-id="{{ obCategory.id }}">{{ obCategory.name }}
                 
                          {# Let's check that the list of child categories is not empty #}
                          {% if obCategory.children.isNotEmpty() %}
                              <ul class="category-child-menu-wrapper">
                                  
                                  {# Render child categories #}
                                  {% for obChildCategory in obCategory.children %}
                                      <li>{{ obChildCategory.name }}</li>
                                  {% endfor %}
                              </ul>
                          {% endif%}
                      </li>
                  {% endfor %}
              </ul>
          {% endif %}
      ```
      
As a result, you should see the category tree.

![](http://images.lovata.com/octobercms/step_3_result_1.jpg)

## Task - 1

Add a check to render categories with active products

## Steps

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
          {# Add condition for category if obCategory.product_count > 0 #}
          {% for obCategory in obCategoryList if obCategory.product_count > 0 %}
          ...
              {# Add condition for child category if obChildCategory.product_count > 0 #}
              {% for obChildCategory in obCategory.children if obChildCategory.product_count > 0 %}
              ...
              {% endfor%}
          {% endfor%}
      ```
      
As a result, you should see the category tree with active products.

![](http://images.lovata.com/octobercms/step_3_result_2.jpg)

**Full page code**
```twig
title = "Index"
url = "/"
is_hidden = 0

[CategoryList]
==
{% set obCategoryList = CategoryList.make().tree() %}
{% if obCategoryList.isNotEmpty() %}
    <ul class="category-menu-wrapper">
        {% for obCategory in obCategoryList if obCategory.product_count > 0 %}
            <li data-id="{{ obCategory.id }}">{{ obCategory.name }}
                {% if obCategory.children.isNotEmpty() %}
                    <ul class="category-child-menu-wrapper">
                        {% for obChildCategory in obCategory.children if obChildCategory.product_count > 0 %}
                            <li>{{ obChildCategory.name }}</li>
                        {% endfor %}
                    </ul>
                {% endif%}
            </li>
        {% endfor %}
    </ul>
{% endif %}
```