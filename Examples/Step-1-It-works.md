Let's start getting acquainted with [Shopaholic](http://octobercms.com/plugin/lovata-shopaholic) plugins and take the first steps:
  1. Install [Toolbox](http://octobercms.com/plugin/lovata-toolbox) plugin.
  2. Install [Shopaholic](http://octobercms.com/plugin/lovata-shopaholic) plugin.
  3. Create first category in backend (for example - "Phones").
  4. Add a [CategoryData](https://github.com/lovata/oc-shopaholic-plugin/wiki/CategoryData) component to any page of your project.
      ```twig
      title = "Index"
      url = "/"
      is_hidden = 0
      
      [CategoryData]
      ==
      ```
  5. We use the [CategoryData](https://github.com/lovata/oc-shopaholic-plugin/wiki/CategoryData) component
to get the [CategoryItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/CategoryItem) class object. Render category name.
      ```twig
      {# Get CategoryItem class object #}
      {# 1 - category ID #}
      {% set obCategory = CategoryData.get(1) %}
      
      {# Render category name #}
      <h1>{{ obCategory.name }}</h1>
      ```
      
As a result, you should see the category name.

**Full page code**
```twig
title = "Index"
url = "/"
is_hidden = 0

[CategoryData]
==
{# Get CategoryItem class object #}
{# 1 - category ID #}
{% set obCategory = CategoryData.get(1) %}

{# Render category name #}
<h1>{{ obCategory.name }}</h1>
```

We made sure that the plugin works! Let's go to **[Step-2]((https://github.com/lovata/oc-shopaholic-plugin/wiki/Step-2-Create-Product-Page))** and create a product page.