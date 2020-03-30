# Useful Malbec Code Snippets
 This is a list of useful Malbec Snippets. <br>
* [Tags](#tags)
    * [Section Tag](#section-tag)
    * [Include Tag](#include-tag)
    * [Menu Tag](#menu-tag)
    * [Form Tag](#form-tag)
* [Blocks](#block)
    * [Paginate Block](#paginate-tag)
    * [Schema Block](#schema-tag)
* [Filters](#filters)
    * [stylesheet_tag](#stylesheet)
    * [javascript_tag](#javascript_tag)
    * [assets_url](#assets_url)
    * [image_tag](#image_tag)
    * [image_url](#image_url)
    * [font_url](#font_url)
    * [form_tag](#form_tag)
    * [field_tag](#field_tag)
* [Visual Editor Components](#visual-editor-components)
    * [Text](#text)
    * [Radio](#radio)
    * [image_picker](#image_picker)
    * [Range](#range)
    * [link_list](#link_list)
    * [Header](#header)
    * [Checkbox](#checkbox)
    * [URL](#url)
    * [Color](#color)
    * [Blocks](#blocks)
* [Available Variables](#available-variables)
    * [Form Template](#form-template)
    * [Pagination Posts](#pagination-posts)
    * [Pagination Events](#pagination-events)
    * [Pagination Tools](#pagination-tools)
    * [Email Layout](#email-layout)
* [Drops](#drops)
    * [Page Drop](#page-drop)
    * [Site Drop](#site-drop)
    * [Theme Drop](#theme-drop)
    * [Post Drop](#post-drop)
    * [Menu Drop](#menu-drop)
    * [Form Drop](#form-drop)
    * [Event Drop](#event-drop)
* [Section Schema](#section-schema)
    * [Header](#header)
    * [Footer](#footer)
* [Activating the full visual editor](#activating-the-full-visual-editor)
## Tags
### Section Tag
Compiles and displays the code in a section. Useful for large sections of a page like header or footer. <br>
```
{% section [section_name] %}
```
### Include Tag
Compiles and displays code in snippet. Useful for small pieces of code that can be used on multiple pages like pagination 
```
{% include [snippet_name] %}
```
### Menu Tag
Displays the menu but only if it belongs to the site calling it. <br>
```
{% menu [menu_id] %}
```
### Form Tag
Displays the form but only if it belongs to the site calling it. <br>
```
{% form [form_id] %}
```
## Block
### Paginate Block
Accepts posts, events or a tag name and the number per page. Sets a var named post or events that you can then loop over. Can be used in a section. The component on the pages uses a section named blog. Allows you to have a blog at any url since each page defines it's own url. or footer. 
```{% paginate posts by 12 %}
     {% for post in posts %}
        {{ post.title }}
     {% endfor %}
{% endpaginate %}
```
```
{% paginate posts.tag_name by 12 %}
```
```
{% paginate events by 12 %}
```
### Schema Block
Should be json of the configuration of the section. This is used for the v editor and sets default settings for this section. Each section must be written to account for these settings. <br>
```json
{% schema %}
{
  "name": "Header",
  "settings": [
    { 
      "type": "radio",
      "id": "align_logo",
      "label": "Logo alignment",
      "default": "left",
      "options": [
        {
          "value": "left",
          "label": "Left"
        },
        {
          "value": "center",
          "label": "Centered"
        }
      ]
    },
    {
      "type": "image_picker",
      "id": "logo",
      "label": "Logo image"
    },
    {
      "type": "range",
      "id": "logo_max_width",
      "label": "Custom logo width",
      "min": 50,
      "max": 250,
      "step": 5,
      "unit": "px",
      "default": 100
    },
    {
      "type": "link_list",
      "id": "main_linklist",
      "label": "Menu",
      "default": "3"
    },
    {
      "type": "header",
      "content": "Announcement bar"
    },
    {
      "type": "checkbox",
      "id": "message",
      "label": "Show announcement",
      "default": false
    },
    {
      "type": "checkbox",
      "id": "home_page_only",
      "label": "Home page only",
      "default": true
    },
    {
      "type": "text",
      "id": "message_text",
      "label": "Text",
      "default": "Announce something here"
    },
    {
      "type": "url",
      "id": "message_link",
      "label": "Link",
      "info": "Optional"
    },
    {
      "type": "color",
      "id": "color_bg",
      "label": "Bar",
      "default": "#7796a8"
    },
    {
      "type": "color",
      "id": "color_text",
      "label": "Text",
      "default": "#fff"
    }
  ]
}
{% endschema %}
```

## Filters
### stylesheet_tag 
Accepts a css file  and Returns stylesheet include tag for the file passed<br>
```
{{ 'path_to_css/style.css' | stylesheet_tag }}
```
### javascript_tag 
Accepts a js file. Returns javascript include tag for the file passed.<br>
```
{{ 'path_to_js/js.js' | javascript_tag }}
```
### assets_url
typically used with one of the above tags
Accepts a css or js file name. Returns it's url<br>
```
{{ 'style.css' | asset_url | stylesheet_tag }}
```
### image_tag
Accepts path to image. Returns image tag with the image file path<br>
```
{{ 'path_to_image/image.jpg' | image_tag }}
```
### image_url
Used with `image_tag`. Accepts an image name. Returns the image path<br>
```
{{ 'image_name' | image_url | image_tag }}
```
### font_url
Accepts font file name. Returns it's url<br>
```
{{ 'font' | font_url }}
```
### form_tag 
Accepts form id. Returns form tag and auth token field
```
<form action='#{form.action}' method='#{form.form_method}' #{options}><input name='authenticity_token' type='hidden' value='#{AuthToken.token}' />
```
```
{{ form_drop | form_tag:"class='test' other_options" }}
```

### field_tag
Accepts field id. Returns field<br>
```
{{ field.id | field_tag }}
```

## Visual editor components
Schema in sections
### text
Displays a text field
```json
{
      "type": "text",
      "id": "message_text",
      "label": "Text",
      "default": "Announce something here"
    }
```
### Radio
Displays a text field
```
{
      "type": "radio",
      "id": "align_logo",
      "label": "Logo alignment",
      "default": "left",
      "options": [
        {
          "value": "left",
          "label": "Left"
        },
        {
          "value": "center",
          "label": "Centered"
        }
      ]
    }
```
### Image_picker
Displays an image picker
```
{
      "type": "image_picker",
      "id": "logo",
      "label": "Logo image"
    }
```
### Range
Displays a range bar
```
{
      "type": "range",
      "id": "logo_max_width",
      "label": "Custom logo width",
      "min": 50,
      "max": 250,
      "step": 5,
      "unit": "px",
      "default": 100
    }
```
### link_list
Tool to pick a menu to display
```
{
      "type": "link_list",
      "id": "main_linklist",
      "label": "Menu",
      "default": "3"
    }
```
### Header
Displays a header in the v editor tool bar
```
{
      "type": "header",
      "content": "Announcement bar"
    }
```
### Checkbox
Displays a checkbox
```
{
      "type": "checkbox",
      "id": "message",
      "label": "Show announcement",
      "default": false
    }
```
### URL
Displays a text box for a url that gets put in an a tag <a href=">
```
{
      "type": "url",
      "id": "message_link",
      "label": "Link",
      "info": "Optional"
    }
```
### Color
Displays a color picker
```
{
      "type": "color",
      "id": "color_bg",
      "label": "Bar",
      "default": "#7796a8"
    }
```
### Blocks
Displays blocks of components
```
"blocks": [
    {
      "type": "link_list",
      "name": "Menu",
      "settings": [
        {
          "type": "text",
          "id": "title",
          "label": "Heading",
          "default": "Quick links"
        },
        {
          "type": "link_list",
          "id": "menu",
          "label": "Menu",
          "default": "footer"
        }
      ]
    },
    {
      "type": "text",
      "name": "Text",
      "settings": [
        {
          "type": "text",
          "id": "title",
          "label": "Heading",
          "default": "Talk about your business"
        },
        {
          "type": "richtext",
          "id": "text",
          "label": "Text",
          "default": "<p>Share store details, promotions, or brand content with your customers.</p>"
        }
      ]
    },
    {
      "type": "newsletter",
      "limit": 1,
      "name": "Newsletter signup",
      "settings": [
        {
          "type": "text",
          "id": "title",
          "label": "Heading",
          "info": "Subscribers will be added to your “accepts marketing” [customer list.](/admin/customers?query=&accepts_marketing=1)",
          "default": "Newsletter"
        }
      ]
    }
  ]
```
Available variables
* `form_notice` - Message that is set in the confirm message of forms
* `form_errors` - form errors
* `page (page_drop)` - see examples below
* `site (site_drop)` - see examples below
* `theme (theme_drop)` - see examples below
* `params` - All rails request params are passed to liquid
* Each setting in the `settings.json` file (current)  is set to it's var - see settings section below

Examples

A form tag will use the template that is assigned to the form. In poweredbyrev.com you can see these examples. 

### Form template 
```
{% if form_notice %}
    <div class='alert alert-success'>{{ form_notice }}</div>
{% elsif form_errors %}
    <div class='alert alert-danger'>
        <ul>
        {% for error in form_errors %}
            <li>{{ error }}</li>
        {% endfor %}
        </ul>
    </div>
{% endif %}
{{ form | form_tag }}

    {% for field in form.form_fields %}
        <div class='form-group'>
            <label for='{{ field.css_id }}'>{{ field.label }}</label>
            {{ field.id | field_tag }}
        </div>
    {% endfor %}
    <button type='submit'>Submit</button>
</form>
```
### Pagination posts
```
{% paginate posts by 1 %}
    {% for post in posts %}
        <div class='col-sm-3'>
            <div class='post'>
            {{ post.title }}
        </div>
        </div>
    {% endfor %}
    {% include paginate %}
{% endpaginate %}
```
### Pagination events
```
{% paginate events by 1 %}
    {% for event in events %}
        <div class='col-sm-3'>
            <div class='post'>
            {{ event.name }}
        </div>
        </div>
    {% endfor %} 
    {% include paginate %}
{% endpaginate %}
```
### Pagination tools
```
<ul class="list--inline pagination">
  {% unless paginate.previous.is_link %}
    <li aria-hidden="true">
      <button class="btn btn--tertiary btn--narrow" disabled>
        {% include 'icon-arrow-left' %}
        <span class="icon__fallback-text">previous</span>
      </button>
    </li>
    {% else %}
    <li>
      <a href="{{ paginate.previous.url }}" class="btn btn--tertiary btn--narrow">
        {% include 'icon-arrow-left' %}
        <span class="icon__fallback-text">previous</span>
      </a>
    </li>
  {% endunless %}
  
  <li class="pagination__text">
    {{ paginate.current_page }}
  </li>
  {% unless paginate.next.is_link %}
    <li aria-hidden="true">
      <button class="btn btn--tertiary btn--narrow" disabled>
        {% include 'icon-arrow-right' %}
        <span class="icon__fallback-text">next</span>
      </button>
    </li>
  {% else %}
    <li>
      <a href="{{ paginate.next.url }}" class="btn btn--tertiary btn--narrow">
        {% include 'icon-arrow-right' %}
        <span class="icon__fallback-text">next</span>
      </a>
    </li>
  {% endunless %}
</ul>
```
### Email layout
Used when sending emails to the mailto fields on forms
```
<!doctype html>
<html class="no-js" lang="">
<head>
  
</head>

<body>
    <h1>{{ form }}</h1>
  {% for param in params %}
    <div>
    {{ param[0] }}: {{ param[1] }}
    </div>
  {% endfor %}
</body>
</html>
```
### Drops
If a drop is available it is called by the `var_name.method`. `Page`, `Site`, and `Theme` are available globally.
```
{{ page.title }}
```
```
{{ site.name }}
```
```
{{ theme.name }}
```
```
{{ post.title }}
```
```
{{ menu.name }}
```
```
{{ form.name }}
```
```
{{ event.name }}
```
### Settings - JSON
For the example below vars will be site like the following
* `color_text`
* `color_body_text`
* `color_sale_text`
* `color_button`
* `color_button_text`
* `color_small_button_text_border`
OTHER TOP LEVEL VARS`
* `sections`
* `content_for_index`
```
{
  "current": {
    "color_text": "#3d4246",
    "color_body_text": "#69727b",
    "color_sale_text": "#557b97",
    "color_button": "#557b97",
    "color_button_text": "#fff",
    "color_small_button_text_border": "#3d4246",
    "color_text_field_text": "#000",
    "color_text_field_border": "#949494",
    "color_text_field": "#fff",
    "color_image_overlay_text": "#fff",
    "color_image_overlay": "#3d4246",
    "image_overlay_opacity": 40,
    "color_borders": "#e8e9eb",
    "color_body_bg": "#fff",
    "type_header_font": "work_sans_n6",
    "type_header_base_size": 26,
    "type_base_font": "work_sans_n4",
    "type_base_size": 16,
    "type_bold_product_titles": false,
    "share_image": "",
    "share_facebook": true,
    "share_twitter": true,
    "share_pinterest": true,
    "social_twitter_link": "",
    "social_facebook_link": "",
    "social_pinterest_link": "",
    "social_instagram_link": "",
    "social_tumblr_link": "",
    "social_snapchat_link": "",
    "social_youtube_link": "",
    "social_vimeo_link": "",
    "favicon": "",
    "enable_ajax": true,
    "sections": {
      "header": {
        "type": "header",
        "settings": {
          "align_logo": "left",
          "logo": "no_man.jpg",
          "logo_max_width": "100",
          "main_linklist": "3",
          "message": "true",
          "home_page_only": "false",
          "message_text": "Announce something here",
          "message_link": "",
          "color_bg": "#7796a8",
          "color_text": "#000000"
        }
      },
      "footer": {
        "type": "footer",
        "settings": {
          "color_footer_bg": "#f5f5f5",
          "color_footer_text": "#3d4246"
        },
        "block_order": [
          "text",
          "newsletter",
          "link_list"
        ],
        "blocks": {
          "link_list": {
            "type": "link_list",
            "settings": {
              "title": "Quick linkss",
              "menu": "footer"
            }
          },
          "text": {
            "type": "text",
            "settings": {
              "title": "Talk about your business",
              "text": "<p>Share store details, promotions, or brand content with your customers.</p>"
            }
          },
          "newsletter": {
            "type": "newsletter",
            "settings": {
              "title": "Newsletter"
            }
          }
        }
      }
    },
    "content_for_index": [
      "hero",
      "featured-collections",
      "feature-row",
      "slideshow"
    ]
  },
  "presets": {
    "Default": {
      "color_text": "#3d4246",
      "color_body_text": "#69727b",
      "color_sale_text": "#557B97",
      "color_borders": "#e8e9eb",
      "color_button": "#557B97",
      "color_button_text": "#fff",
      "color_small_button_text_border": "#3d4246",
      "color_text_field": "#fff",
      "color_text_field_text": "#000",
      "color_text_field_border": "#949494",
      "color_image_overlay_text": "#fff",
      "color_image_overlay": "#3d4246",
      "image_overlay_opacity": 40,
      "color_body_bg": "#fff",
      "type_header_font": "work_sans_n6",
      "type_header_base_size": 26,
      "type_base_font": "work_sans_n4",
      "type_base_size": 16,
      "type_bold_product_titles": false,
      "share_facebook": true,
      "share_twitter": true,
      "share_pinterest": true,
      "sections": {
        "header": {
          "type": "header",
          "settings": {
            "align_logo": "left",
            "logo": null,
            "logo_max_width": 100,
            "main_linklist": "3",
            "message": false,
            "home_page_only": true,
            "message_text": "Announce something here",
            "message_link": null,
            "color_bg": "#7796a8",
            "color_text": "#fff"
          }
        },
        "footer": {
          "type": "footer",
          "settings": {
            "color_footer_bg": "#F5F5F5",
            "color_footer_text": "#3d4246"
          },
          "blocks": {
            "link_list": {
              "type": "link_list",
              "settings": {
                "title": "Quick links",
                "menu": "footer"
              }
            },
            "text": {
              "type": "text",
              "settings": {
                "title": "Talk about your business",
                "text": "<p>Share store details, promotions, or brand content with your customers.</p>"
              }
            },
            "newsletter": {
              "type": "newsletter",
              "settings": {
                "title": "Newsletter"
              }
            }
          },
          "block_order": [
            "link_list",
            "text",
            "newsletter"
          ]
        }
      },
      "content_for_index": [
        "hero",
        "featured-collections",
        "feature-row",
        "slideshow"
      ]
    }
  }
}
```
## Drop
### Page Drop
```
class PageDrop < Liquid::Drop

  def initialize(page)
    @page = page
  end

  def title
    @page['title']
  end

  def content
    @page['content'].body.html_safe? ? @site['content'].body.html_safe : ''
  end

  def custom_css
    @page['custom_css']
  end

  def path
    @page['path']
  end

  def url
    "//#{ThisSite.this_site.domain}/#{@page['path']}"
  end

end
```
### Site Drop
```
class SiteDrop < Liquid::Drop

  def initialize(site)
    @site = site
  end

  def id
    @site['id']
  end

  def name
    @site['name']
  end

end
```
### Theme Drop
```
class ThemeDrop < Liquid::Drop

  def initialize(theme)
    @theme = theme
  end

  def id
    @theme['id']
  end

  def name
    @theme['name']
  end

end
```
### Post Drop
```
class PostDrop < Liquid::Drop
  def initialize(post)
    @post = post
  end

  def id
    @post['id']
  end

  def title
    @post['title']
  end

  def sub_title
    @post['sub_title']
  end

  def content
    compile(@post['content'])
  end

  def excerpt
    @post['excerpt'].blank? ? '' : @post['excerpt'].html_safe
  end

  def image_url
    @post.image.service_url
  end

  def published_at
    @post['published_at']
  end

  def path
    @post['path']
  end

  def tags
    tags = []
    @post.tags.each do |t|
      tags.push(t.attributes)
    end
    return tags
  end

  def url
    @post['path'].first == '/' ? "//#{ThisSite.this_site.domain}#{@post['path']}" : "//#{ThisSite.this_site.domain}/#{@post['path']}"
  end

  #def author
  #  "#{@post['first_name']} #{@post['last_name']}"
  #end
  # 
  def compile(liquid, vars = {})
    template = Liquid::Template.parse(liquid) # Parses and compiles the template
    @alt_layout = template.root.nodelist[0].instance_variable_get(:@layout)
    template.render(vars)
  end
end
```
### Menu Drop
```
class MenuDrop < Liquid::Drop
  def initialize(menu)
    @menu = menu
  end

  def name
    @menu['name']
  end

  def menu_items
    items = []
    @menu.menu_items.where(parent: nil).each do |i|
      sub_items = []
      i.children.each do |c|
        sub_items.push(c.attributes)
      end
      item = i.attributes
      item['children'] = sub_items
      items.push(item)
    end
    return items
  end

end
```
### Form Drop
```
class FormDrop < Liquid::Drop

  def initialize(form)
    @form = form
  end

  def name
    @form['name']
  end

  def action
    "#{@form['action'].gsub(/\/$/, '')}/#{@form['name']}"
  end

  def form_method
    @form['method']
  end

  def form_fields
    fields = []
    @form.form_fields.each do |i|
      fields.push(i.attributes)
    end
    return fields
  end
end
```
### Event Drop
```
class EventDrop < Liquid::Drop

  def initialize(event)
    @event = event
  end

  def name
    @event['name']
  end

  def start_at
    @event['start_at']
  end

  def end_at
    @event['end_at']
  end

  def address
    @event['address']
  end

  def address2
    @event['address']
  end

  def city
    @event['city']
  end

  def state
    @event['state']
  end

  def zip
    @event['zip']
  end

  def description
    @event['description']
  end

end
```
### Section Schema
```
{% schema %}
    {
  "name": "Header",
  "settings": [
    {
      "type": "radio",
      "id": "align_logo",
      "label": "Logo alignment",
      "default": "left",
      "options": [
        {
          "value": "left",
          "label": "Left"
        },
        {
          "value": "center",
          "label": "Centered"
        }
      ]
    },
    {
      "type": "image_picker",
      "id": "logo",
      "label": "Logo image"
    },
    {
      "type": "range",
      "id": "logo_max_width",
      "label": "Custom logo width",
      "min": 50,
      "max": 250,
      "step": 5,
      "unit": "px",
      "default": 100
    },
    {
      "type": "link_list",
      "id": "main_linklist",
      "label": "Menu",
      "default": "3"
    },
    {
      "type": "header",
      "content": "Announcement bar"
    },
    {
      "type": "checkbox",
      "id": "message",
      "label": "Show announcement",
      "default": false
    },
    {
      "type": "checkbox",
      "id": "home_page_only",
      "label": "Home page only",
      "default": true
    },
    {
      "type": "text",
      "id": "message_text",
      "label": "Text",
      "default": "Announce something here"
    },
    {
      "type": "url",
      "id": "message_link",
      "label": "Link",
      "info": "Optional"
    },
    {
      "type": "color",
      "id": "color_bg",
      "label": "Bar",
      "default": "#7796a8"
    },
    {
      "type": "color",
      "id": "color_text",
      "label": "Text",
      "default": "#fff"
    }
  ]
}
{% endschema %}
```
## Section using settings
### Header 
```
{% if sections['header']['settings']['message'] == 'true' %}
    {% if sections['header']['settings']['home_page_only'] == 'false' or page.path == '/'  %}
        <div class='announcement-bar' style="background-color: {{ sections['header']['settings']['color_bg']}}; color: {{ sections['header']['settings']['color_text'] }};">
            {% if sections['header']['settings']['message_link'] !='' %}
                <a href='{{ sections['header']['settings']['message_link'] }}'>{{ sections['header']['settings']['message_text'] }}</a>
            {% else %}
                {{ sections['header']['settings']['message_text'] }}
            {% endif %}
        </div>
    {% endif %}
{% endif %}

{% if sections['header']['settings']['align_logo'] == 'center' %}
    <div class='text-center'>
{% else %}
    <div class='text-left'>
{% endif %}
{% capture logo_style %}
    style='max-width: {{ sections['header']['settings']['logo_max_width'] }}px;'
{% endcapture %}

    {% if sections['header']['settings']['logo'] != '' %}
        {{ sections['header']['settings']['logo'] | image_tag:logo_style }}
    {% endif %}
    
</div>

{% if sections['header']['settings']['main_linklist'] != "" %}
<div>
    
    {% menu sections['header']['settings']['main_linklist'] %}
</div>
{% endif %}


{% schema %}
    {
  "name": "Header",
  "settings": [
    {
      "type": "radio",
      "id": "align_logo",
      "label": "Logo alignment",
      "default": "left",
      "options": [
        {
          "value": "left",
          "label": "Left"
        },
        {
          "value": "center",
          "label": "Centered"
        }
      ]
    },
    {
      "type": "image_picker",
      "id": "logo",
      "label": "Logo image"
    },
    {
      "type": "range",
      "id": "logo_max_width",
      "label": "Custom logo width",
      "min": 50,
      "max": 250,
      "step": 5,
      "unit": "px",
      "default": 100
    },
    {
      "type": "link_list",
      "id": "main_linklist",
      "label": "Menu",
      "default": "3"
    },
    {
      "type": "header",
      "content": "Announcement bar"
    },
    {
      "type": "checkbox",
      "id": "message",
      "label": "Show announcement",
      "default": false
    },
    {
      "type": "checkbox",
      "id": "home_page_only",
      "label": "Home page only",
      "default": true
    },
    {
      "type": "text",
      "id": "message_text",
      "label": "Text",
      "default": "Announce something here"
    },
    {
      "type": "url",
      "id": "message_link",
      "label": "Link",
      "info": "Optional"
    },
    {
      "type": "color",
      "id": "color_bg",
      "label": "Bar",
      "default": "#7796a8"
    },
    {
      "type": "color",
      "id": "color_text",
      "label": "Text",
      "default": "#fff"
    }
  ]
}
{% endschema %}
```
### Footer 
```
<div class="footer">
    <div class="container">
        <div class="row">
        {% for block_order in sections['footer']['block_order'] %}
            <div class="col">
                {{ sections['footer']['blocks'][block_order]['settings']['title'] }}
            </div>
        {% endfor %}
    </div>    
    </div>
    
    


</div>

{% schema %}
{
  "name": "Footer",
  "max_blocks": 4,
  "settings": [
    {
      "type": "header",
      "content": "Color"
    },
    {
      "type": "color",
      "id": "color_footer_bg",
      "label": "Background",
      "default": "#F5F5F5"
    },
    {
      "type": "color",
      "id": "color_footer_text",
      "label": "Text",
      "default": "#3d4246"
    }
  ],
  "blocks": [
    {
      "type": "link_list",
      "name": "Menu",
      "settings": [
        {
          "type": "text",
          "id": "title",
          "label": "Heading",
          "default": "Quick links"
        },
        {
          "type": "link_list",
          "id": "menu",
          "label": "Menu",
          "default": "footer"
        }
      ]
    },
    {
      "type": "text",
      "name": "Text",
      "settings": [
        {
          "type": "text",
          "id": "title",
          "label": "Heading",
          "default": "Talk about your business"
        },
        {
          "type": "richtext",
          "id": "text",
          "label": "Text",
          "default": "<p>Share store details, promotions, or brand content with your customers.</p>"
        }
      ]
    },
    {
      "type": "newsletter",
      "limit": 1,
      "name": "Newsletter signup",
      "settings": [
        {
          "type": "text",
          "id": "title",
          "label": "Heading",
          "info": "Subscribers will be added to your “accepts marketing” [customer list.](/admin/customers?query=&accepts_marketing=1)",
          "default": "Newsletter"
        }
      ]
    }
  ]
}
{% endschema %}
```
## Activating the full visual editor
* Create a template named index.liquid
* Add `{{ content_for_index }}` to the file
* Create sections with schema. See `(rich-text.liquid, hero.liquid, image-bar.liquid)` on the poweredbyrev.com examples. 