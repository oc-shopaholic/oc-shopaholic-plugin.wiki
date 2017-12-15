# Step-2: Create product page.

## Task

Create product page with URL "/product/:slug". Render product name, description. Render offer images, price.

## Steps

  1. Create your first product in backend (for example "Samsung Galaxy S9").
![](http://images.lovata.com/octobercms/step_2_product_form.jpg)
  2. Activate your first product in backend.
  3. Attach your product to category (for example "Phones", we created the category "Phones" in [Step-1](https://github.com/lovata/oc-shopaholic-plugin/wiki/Step-1-It-works)).
  4. Create your first offer for the product (for example "Samsung Galaxy S9 Gold, 128Gb").
![](http://images.lovata.com/octobercms/step_2_offer_form.jpg)
  5. Activate your first offer in backend.
  6. Attache images to the your first offer in backend. 
  7. Save your first product in backend.
  8. Set currency value in Shopaholic settings
![](http://images.lovata.com/octobercms/step_2_currency_settings.jpg)
  9. Create new page "product".
      ```twig
      title = "Product"
      url = "/product/:slug"
      is_hidden = 0
      
      [ProductPage]
      slug = "{{ :slug }}"
      slug_required = 1
      ==
      ```
  10. We use the [ProductPage](https://github.com/lovata/oc-shopaholic-plugin/wiki/ProductPage) component
     to get the [ProductItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/ProductItem) class object. Render product name and description.
      ```twig
      {# Get product item #}
      {% set obProduct = ProductPage.get() %}
 
      <div data-id="{{ obProduct.id }}">
          <h1>{{ obProduct.name }}</h1>
          <div>{{ obProduct.description|raw }}</div>
      </div>
      ```
  11. Get first [OfferItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/OfferItem) class object
from [ProductItem](https://github.com/lovata/oc-shopaholic-plugin/wiki/ProductItem) class object and render offer price and images.
      ```twig
      {# Get product item #}
      {% set obProduct = ProductPage.get() %}

      <div data-id="{{ obProduct.id }}">
          <h1>{{ obProduct.name }}</h1>
          <div>{{ obProduct.description|raw }}</div>
      
          {# Get first offer item #}
          {% set obOffer = obProduct.offer.first() %}
          {% if obOffer.isNotEmpty() %}
              {% if obOffer.images.isNotEmpty() %}
                  {% for obImage in obOffer.images %}
                      <img src="{{ obImage.getThumb(100, 100) }}" title="{{ obImage.title }}" alt="{{ obImage.description }}">
                  {% endfor %}
                  <br>
              {% endif %}
              <span>Price: {{ obOffer.price }} {{ obOffer.currency }}</span>
              <br>
              <span>Old price: {{ obOffer.old_price }} {{ obOffer.currency }}</span>
          {% endif %}
      </div>
      ```
  12. Go to the URL "product/samsung-galaxy-s9"
  
As a result, you should see the category name.

![](http://images.lovata.com/octobercms/step_2_results_2.jpg)

**Full page code**
```twig
title = "Product"
url = "/product/:slug"
is_hidden = 0

[ProductPage]
slug = "{{ :slug }}"
slug_required = 1

{# Get product item #}
{% set obProduct = ProductPage.get() %}

<div data-id="{{ obProduct.id }}">
    <h1>{{ obProduct.name }}</h1>
    <div>{{ obProduct.description|raw }}</div>

    {# Get first offer item #}
    {% set obOffer = obProduct.offer.first() %}
    {% if obOffer.isNotEmpty() %}
        {% if obOffer.images.isNotEmpty() %}
            {% for obImage in obOffer.images %}
                <img src="{{ obImage.getThumb(100, 100) }}" title="{{ obImage.title }}" alt="{{ obImage.description }}">
            {% endfor %}
            <br>
        {% endif %}
        <span>Price: {{ obOffer.price }} {{ obOffer.currency }}</span>
        <br>
        <span>Old price: {{ obOffer.old_price }} {{ obOffer.currency }}</span>
    {% endif %}
</div>
```

Let's go to **[Step-3](https://github.com/lovata/oc-shopaholic-plugin/wiki/Step-3-Render-Catalog-Menu)** and render category tree.