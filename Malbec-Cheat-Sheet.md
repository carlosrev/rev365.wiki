
| TERM | DEFINITION | EXAMPLE |
| --- | --- | --- |
| Handle | Used to access the attributes of a Liquid object. |<!-- the content of the About Us page -- > {{ pages.about-us.content }}
| Truthy | All values in Liquid are truthy, with the exception of nil and false. | {% assign tag = cat.slug %} {% else %} {%assign tag = '' %} {% endif %} 
| Falsy | The only values that are falsy in Liquid are nil and false. nil is returned when a Liquid object doesn’t have anything to return.|{% if collection.image %} <!-- output collection image -- > {% endif %}
| == | equals | {% if section.blocks.size == 0 %} {% include 'no-blocks' %} {% endif %}
| != | does not equal |{% if wine["color"] != "" %}<h4>COLOR</h4><p>{{ wine[""color""] }}</p>{% endif %}
| or | condition A or condition B | {% if sections['header']['settings']['home_page_only'] == 'false' or page.path == '/'  %}
| and | condition A and condition B | {%- if section.settings.hero_layout == 'full_width' and section.settings.hero_size == 'adapt' -%} {%- endif -%}
| contains | checks for the presence of a substring inside a string or array | {% if cocktail['bottle'] != blank %} <img alt=""class="recipe-image" src="{{ cocktail['bottle'] }}" {%if cocktail['title'] contains 'Toddy' %}style="max-width: 300px;"{%else%}style="max-width: 140px;"{% endif %}>
| Whitespace Control | In Liquid, you can include a hyphen in your tag syntax {{-, -}}, {%-, and -%} to strip whitespace from the left or right side of a rendered tag.|{%- assign wrapper_height = 100 divided_by: min_aspect_ratio -%} <style> .hero-{{ section.id }} {height: {{- wrapper_height -}}vw !important; } </style> {%- endif -%}
| Strings | Strings are declared by wrapping the variable’s value in single or double quotes. | {% assign featured = 'featured-posts' %}
| Numbers | Numbers include floats and integers. | {% paginate zoom-backgrounds by 99 %}
| Booleans | Booleans are either true or false. No quotations are necessary when declaring a boolean. | {% if sections['header']['settings']['message'] == 'true' %}
| Arrays | Arrays hold a list of variables of all types. To access items in an array, you can loop through each item in the array using a for tag or a tablerow tag. | {% for tag in product.tags %} {{ tag }} {% endfor %}
| {% for %} | Repeatedly executes a block of code. | {% for product in collection.products %} {{ product.title }} {% endfor %}
| {% else %} | Specifies a fallback case for a for loop which will run if the loop has zero length (for example, you loop over a collection that has no products) | {% for product in collection.products %} {{ product.title }} {% else %} This collection is empty. {% endfor %}
| {% cycle %} | Loops through a group of strings and outputs them in the order that they were passed as parameters. Each time cycle is called, the next string that was passed as a parameter is output. | {% cycle 1, 2 %}
| {% tablerow %} | Generates an HTML < table >. Must be wrapped in an opening < table > and closing < /table > HTML tags. |< table style='display: inline-table; text-align: left; '> < tr > < td style='padding-right: 10px'> < label for='user_email' >Email< /label> < /td > < td > < input type='email' name='user[email]' id='user_email' required /> < /td > < /tr > < tr > < td style='padding-right: 10px'> < label for='user_password' > Password < /label > < /td > < td > <input type='password' name='user[password]' id='user_password' required /> < /td > < /tr > < /table >
| {% include %} | Inserts a snippet from the snippets folder of a theme. | {% if section.blocks.size == 0 %} {% include 'no-blocks' %} {% endif %}
| {% paginate %} | The paginate tag works in conjunction with the for tag to split content into numerous pages. It must wrap a for tag block that loops through an array. | {% paginate events by 10 %} {% for event in events %} <div class='col-sm-3'> <div class='post'> {{ event.name }} {{ event.website }} </div> </div> {% endfor %} {% endpaginate %}
| {% section %} | Inserts a section from the sections folder of a theme.  |{% section header3 %} {% elsif wine or cocktail %} {% section header3 %}
| {% form %} | Creates an HTML <form> element with all the necessary attributes (action, id, etc.) and <input> to submit the form successfully.  | {% form 28 %}
| {% if %} | Executes a block of code only if a certain condition is met. |{% if post_tag.category %} {% assign display_tag = post_tag.name %}
{% endif %}
| {% elsif %} / {% else %} | Adds more conditions within an if or unless block. | {% if post_tag.category %} {% assign display_tag = post_tag.name %} {% else %} {% assign display_tag = '' %} {% endif %}
| {% case %} / {% when %} | Creates a switch statement to compare a variable with different values. case initializes the switch statement and when compares its values. | {% case section.blocks.size %} {% when 1 %} {%- assign column_size = '' -%} {% when 2 %} {%- assign column_size = 'medium-up--one-half' -%} {% when 3 %} {%- assign column_size = 'medium-up--one-third' -%} {% else %} {%- assign column_size = 'medium-up--one-quarter' -%} {% endcase %}
| {% unless %} | Similar to if, but executes a block of code only if a certain condition is not met. | {% unless section['settings']['full_width'] %} medium-up--two-thirds medium-up--push-one-sixth {% endunless %}
| {% assign %} | Creates a new variable. |{% assign display_tag = post_tag.name %} {% else %} {% assign display_tag = '' %} {% endif %}
| {% capture %} | Captures the string inside of the opening and closing tags and assigns it to a variable. Variables created through {% capture %} are strings. | {% capture current %}{% cycle 1, 2 %}{% endcapture %}
| date | Converts a timestamp into another date format. | {{ post.published_at l date: "%B %d, %Y" }}
| default | Sets a default value for any variable with no assigned value. Can be used with strings, arrays, and hashes. | {%- assign min_aspect_ratio = section.settings.image.aspect_ratio l default: 2.0 -%}
| placeholder_svg_tag | Takes a placeholder name and outputs a placeholder SVG illustration. An optional argument can be supplied to include a custom class attribute on the SVG tag. | {{ 'image' l placeholder_svg_tag: 'placeholder-svg' }}
| divided_by | Divides an output by a number. The output is rounded down to the nearest integer. | {%- assign wrapper_height = 100 l divided_by: min_aspect_ratio -%}
| plus | Adds a number to an output. | {% assign rate_num = wine["rate"] l plus: 0 %}
| times | Multiplies an output by a number. | {%- assign min_width = slide_width l times: 100 l divided_by: max_width -%}
| modulo | Divides an output by a number and returns the remainder. | {% assign odd_col = forloop.index l modulo: 4 %}
| asset_url | Returns the URL of a file in the ‘assets’ folder of a theme. |  {{ 'https://code.jquery.com/jquery-3.4.1.min.js' l assets_url l javascript_tag: "defer" }}
| img_url | Returns the URL of an image. Accepts an image size as a parameter. | {{ block.settings.image l img_url: '300x300' }}
| first | Returns the first element of an array. | {% assign cat = post.categories l first %}
| reverse | Reverses the order of the items in an array. | {% assign sortedProducts = cocktails l sort: "id" l reversed %}
| size  |  Returns the length of a string or an array. | {% if section.blocks.size == 0 %}
| sort | Sorts the elements of an array by a given attribute. | {% assign sortedProducts = cocktails l sort: "id" l reversed %}
| stylesheet_tag | Generates a link tag that points to the given stylesheet. | {{ 'style.css' l assets_url l stylesheet_tag }}
| script_tag | Generates a script tag. | {{ 'https://code.jquery.com/jquery-3.4.1.min.js' l javascript_tag: "defer" }}
| append | Appends characters to a string. | {{ post.title l append: " l Fitzroy Chenal" }}
| escape | Escapes a string. | {{ block.settings.cta_label l escape }}
| split | The split filter takes on a substring as a parameter. The substring is used as a delimiter to divide a string into an array. | {% assign ingredients = cocktail['ingredients'] l split: "~" %}
| strip_html | Strips all HTML tags from a string. |  {{ post.content l strip_html l truncate l 200 }}
| truncate | Truncates a string down to ‘x’ characters, where x is the number passed as a parameter. | {{ post.excerpt l strip_html l truncate l 400 }}
| section.id | For static sections, returns the section's file name without .liquid. For dynamic sections, returns a dynamically generated ID. | <style> .hero-{{ section.id }} {height: {{- wrapper_height -}}vw !important;} </style>
| section.settings | Returns an object of the section settings set in the theme editor. Retrieve setting values by referencing the setting's unique id. | <a href="{{ section.settings.button_link }}" class="btn hero__btn"> {{ section.settings.button_label l escape }} </a>
| page.content | Returns the content of a page. | <div class="about-container__content col-md-6 col-sm-12  ps-xs-15 ps-md-50 c-pt-sm-50"> {{ page.content }} </div>
| page.title | Returns the title of a page. | < h1 class="h2 color-white mb-20"> {{ page.title }}< /h1 >
| product.images | Returns an array of the product’s images. Use the product_img_url filter to link to the product image on Shopify’s Content Delivery Network. | <img class="product-image" src="{{ product.image }} img>
| product.title | Returns the title of the product. |  < h2 class="h2 color-white">{{ product.title  }}</h2 >
| product.location | Returns the location of the product. | < h4 class="h3 color-white prod-subtitle">{{ product.location  }}</h4 >
| product.content | Returns the description of the product. Alias for product.description. |  < div class="product-description"> {{ product.content }}</div >
| paginate.items | Returns the total number of items to be paginated. For example, if you are paginating a collection of 120 products, paginate.items would return 120. | < h3 class='blog-h'>{{ paginate.items }} Results for "{{ params['q'] }}" </h3>
| block.settings | Returns an object of the block settings set in the theme editor. Retrieve setting values by referencing the setting's unique id. | < h3 class="image-bar__caption">{{ block.settings.cta_label l escape }} </h3>
| block.shopify_attributes | Returns a string representing the block's attributes. The theme editor's JavaScript API uses a block's shopify_attributes to identify blocks and listen for events. No value for block.shopify_attributes is returned outside the theme editor. | < div class="grid__item {{ column_size }}" {{ block.shopify_attributes }} >
| block.id | Returns a unique ID dynamically generated by Shopify. | < div class="image-bar__item image-bar__item--{{ block.id }}