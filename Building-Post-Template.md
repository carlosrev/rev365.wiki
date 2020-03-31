## Building Post Template
In templates -> `post.liquid` is where the template needs to be built. 

There are blogs and post. 
* A post can belong to a blog or not belong to a blog
* It can be searchable, visible and published. 
* Searchable keeps it from search results. 
* Visible is to hide it after it's been published.

There is a paginate tag that allows you to select n number of posts from a blog or that is tagged. Below is an example of selecting 100 posts tagged home-slider sorted by column order ascending.

You can access a posts tags with `post.tags`. 

You can use this for a reference [Tags and Filters and Other helpful stuff](https://github.com/carlosrev/rev365/wiki/Useful-Malbec-Code-Snippets).

```
{% paginate posts.home-slider by 100 order asc %}
    {% for post in posts %}
        <li>
                <div class="uk-flex uk-flex-wrap uk-child-width-1-2@m">
                    <div class="text-content uk-flex-last uk-flex-first@m">
                        <h1>{{ post.title }}</h1>
                        <a href="{{ post.path }}" class="new-btn">Get Started <span></span></a>
                    </div>
                    {% if post.sub_title %}
                    <div class="img-content uk-background-cover" style="background-position-y: {{ post.sub_title }};"
                        data-src="{{ post.image_url }}" uk-img>
                    </div>
                    {% else %}
                    <div class="img-content uk-background-cover" 
                        data-src="{{ post.image_url }}" uk-img>
                    </div>
                    {% endif %}
                   
                </div>
            </li>
        
    {% endfor %}
{% endpaginate %}
```
## What to Avoid
[You can see list of things to avoid when developing theme here.](https://github.com/carlosrev/rev365/wiki/What-to-Avoid-in-Theme-Development)