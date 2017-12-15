# Step-2: Render the catalog menu using the category tree.

## Task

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