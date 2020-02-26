1{% set obCategory = CategoryPage . get () %}   

{% set obProductList = ProductList . сделать (). sort ( ProductList . getSorting ()). активный (). категория ( obCategory . id ) %} {%, если obProductList . isNotEmpty () %} < div class = "product-list-wrapper" > {% для obProduct в obProductList %} < div data - id =   
  
    
         
            "{{obProduct.id}}" > <h1> {{ obProduct . имя }} </ h1 > {%, если obProduct . preview_image не является пустым %} < img src = "{{obProduct.preview_image.path}}" title = "{{obProduct.preview_image.title}}" alt = "{{obProduct.preview_image.description}}" >> {% endif %} <div> {{ obProduct . preview_text }} </ div > <
                
                  
                    
                
                
            
        {% endfor %} </ div > {% endif %} 