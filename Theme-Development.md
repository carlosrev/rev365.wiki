# Theme Development
* [Index Settings](#index-settings)
* [Schema](#schema)
* [Pagination](#pagination)
* [Layout](#layout)
* [URLs](#urls)
* [API](#api)
* [Important Notes](#important-notes)
* [What to Avoid](#what-to-avoid)

The example theme I provided is built with bootstrap. Replace the bootstrap classes with your classes if not using it. If you are not using bootstrap you will need to remove the link to it in the header. 

## Index Settings

The index page is built by the v-editor. It uses the `settings.json` and `schema.json` and section files to build the home page. In `index.liquid` you will see this code 
```
{{ content_for_index }}
```
That corresponds with a key in the `settings.json` file. All current settings are under the key current in the `settings.json` file. The key in the `settings.json` file also indicates the section order. Sections that have blocks will have a `block_order` key.

```
"content_for_index": [
      "hero",
      "search",
      "popular-posts",
      "bottom-hero"
    ]
```
All top level settings under current (color_text and others) are theme settings and can be access anywhere in the theme like
```
{{ color_text }}
```
The next key is "sections". This is different sections settings. Each section has to have a unique key. Here is an example of a section with the key header. The type is used to pull the section file. 
```
"header": {
        "type": "header",
        "name": "header",
        "settings": {
          "main_linklist": "main",
          "message": "false",
          "home_page_only": "false",
          "message_text": "Announce something here",
          "message_link": "",
          "color_bg": "#004F78",
          "color_text": "#FFFFFF"
        }
      }
```
Every section other than header and footer will have their settings in a var named section. Please see your header.liquid section for an example.
For now to access the header and footer settings in their section.
```
{{ sections['header']['settings']['main_linklist'] }}
```
The footer will be footer instead of header. 
## Schema


The schema at the bottom of each section defines the section and tells the v-editor how to display it's settings input fields. 

**BUG:** _When creating a new section I have noticed that the name field sometimes doesn't get saved in settings.json. Please make sure your section settings follow the same format as other sections in the example theme you were provided._

In the schema block you will set sections like
```
{
      "type": "link_list",
      "id": "main_linklist",
      "label": "Menu",
      "default": "3"
    }
```
This is an example of a `link_list` setting. This tells the v-editor to display the link list selector. Each id must be unique within the schema settings. 

The `schema.json` file handles the theme settings v-editor fields. It works in the same way the section schema works. 

You can get a basic idea of the system here [ Tags and Filters and Other helpful stuf](https://github.com/carlosrev/rev365/wiki/Useful-Malbec-Code-Snippets). It gives the drops for a few objects like post and page and tries to explain the tags and filters. 

## Pagination
One of the more important liquid tags is paginate. There are currently 3 objects to use paginate with: 
* posts - Can be used with tags
* events
* documents - Can be used with tags
The basic paginate tags looks like this.
```
{% paginate object by n %}
{% endpaginate %}
```
That will return n objects paginated. For objects that have tags you can string those afte the objec
```
{% paginate object.tag_name.tag_name2 by n %}
{% endpaginate %}
```
You can also pass it variables as the tag names.
```
{% assign mytag = 'tag_name' %}
{% paginate posts.mytag by 12 %}
{% endpaginate %}
```
You can also order it by a column of that object. 
```
{% paginate posts.mytag by 12 published_at asc %}
{% endpaginate %}
```
The objects will be returned in a variable of named after the object you pass it
* posts will be put in a variable named posts
* events will be put in a variable named events
* documents will be put in a variable named documents. 
You will also have access to a hash named paginate to handle the pagination. Here is the code where that creates that hash.
```
pagination['collection'] = paginated_collection
pagination['current_offset'] = (current_page - 1) * @page_size
pagination['current_page'] = current_page
pagination['page_size'] = @page_size
pagination['pages'] = page_count
pagination['items'] = paginated_collection.blank? ? 0 : paginated_collection.total_entries
pagination['previous'] = link('&laquo; Previous'.html_safe, current_page - 1) unless 1 >= current_page
pagination['next'] = link('Next &raquo;'.html_safe, current_page + 1) unless page_count < current_page + 1
pagination['parts'] = []
```
Here is a more complete example of the paginate tag
```
{% paginate posts by 12 %}
     {% for post in posts %}
          {{ post.title }}
     {% endfor %}

     {% include paginate %}
{% endpaginate %}
```
## Layout

**Blogs** - Under content you will see blogs. You can have multiple blogs on a site. They will be located at site_url/blog_slug. They require a template. The default is blog.liquid. When using the paginate tag it will pull post just for that blog. 

**Tags** - Under content you will see Tags. Here is where you create your tags. This can further segment your posts. If you are on a blog page and use paginate with tags. It will pull posts that have that tag and belong to that blog. If you use the paginate somewhere other then a blog page it will pull any post with that tag. 

**Alternate layouts** - You can use an alternate layout for pages and posts by using the layout liquid tag at the top of your post or page template file. In the below code a liquid file under the Layout section named alternate_layout_file_name.liquid will be used instead of theme.liquid. 
```
{% layout alternate_layout_file_name %}
```
Under the Templates header you will see post.liquid, page.liquid, blog.liquid and some others. Any object that has a template selection on it needs to have a template here. For example if you create a post, there is a side column that has a template selection. The template selected is what is used to display the content. 

You can create new templates by added a postfix to the name. For example you will notice form.question.liquid. That is a second form template that can be chosen when creating forms. 

## URLs
* `/slug` - Can be a post, page, or blog. 
* `/blog_slug/tag_name` - tag url
* `/blog_slug/tag/tag_name` - tag url
* `/blog_slug?tag=tag_name` - tag url
* `/events/event_slug` - event url (I haven't talked about events here. I don't think you will be using them and I need to look them over and make some changes at some point. 

## API
## Theme and ThemeFile API 

** All requests require X-User-Email, X-User-Token and X-Api-Token and need to specify subdomain. ** 

***

### Theme

**GET** `/api/v1/themes`

Description: Returns all Themes

Example: 

`curl -X GET https://demo.malbec365.com/api/v1/themes -H "Content-Type: application/json" -H "X-User-Email: USER_EMAIL" -H "X-User-Token: USER_AUTH_TOKEN" -H "X-Api-Token: SITE_API_TOKEN"` 

Response: 

`{
  "themes":[
    {
      "id":25,
      "name":"testing",
      "created_at":"2020-09-10T13:40:35.518Z",
      "updated_at":"2020-09-14T11:53:47.369Z",
      "default":false,
      "site_id":23
    },
    {
      "id":18,
      "name":"demo",
      "created_at":"2020-04-01T06:47:44.333Z",
      "updated_at":"2020-09-14T11:54:06.753Z",
      "default":true,
      "site_id":23
    }
  ]
}` 

***

**POST** `/api/v1/themes `

Description: Creates a Theme  

Allowed params for creating: "name", "default" 

Example: 

`curl -X POST https://demo.malbec365.com/api/v1/themes -H "Content-Type: application/json" -H "X-User-Email: USER_EMAIL" -H "X-User-Token: USER_AUTH_TOKEN" -H "X-Api-Token: SITE_API_TOKEN" -d '{"name":"test theme", "default":"false"}'`

Response: 

`{
  "id":28,
  "name":"test theme",
  "created_at":"2020-09-17T11:11:15.153Z",
  "updated_at":"2020-09-17T11:11:15.153Z",
  "default":false,
  "site_id":23
}` 

***

**GET** `/api/v1/themes/:id`

Description: Returns a specific Theme 

Example: 

`curl -X GET https://demo.malbec365.com/api/v1/themes/28 -H "Content-Type: application/json" -H "X-User-Email: USER_EMAIL" -H "X-User-Token: USER_AUTH_TOKEN" -H "X-Api-Token: SITE_API_TOKEN"` 

Response: 

`{
  "id":28,
  "name":"test theme",
  "created_at":"2020-09-17T11:11:15.153Z",
  "updated_at":"2020-09-17T11:11:15.153Z",
  "default":false,
  "site_id":23
}`

***

**PATCH** `/api/v1/themes/:id`

**PUT** `/api/v1/themes/:id`

Description: Updates a specific Theme 

Allowed params for updating: "name", "default" 

Example: 

`curl -X PATCH https://demo.malbec365.com/api/v1/themes/28 -H "Content-Type: application/json" -H "X-User-Email: USER_EMAIL" -H "X-User-Token: USER_AUTH_TOKEN" -H "X-Api-Token: SITE_API_TOKEN" -d '{"name":"updated theme"}'` 

Response: 

`{
  "id":28,
  "name":"updated theme",
  "created_at":"2020-09-17T11:11:15.153Z",
  "updated_at":"2020-09-17T11:28:08.552Z",
  "default":false,
  "site_id":23
}`

***

**DELETE** `/api/v1/themes/:id`

Description: Deletes a specific Theme 

Example: 

`curl -X DELETE https://demo.malbec365.com/api/v1/themes/28 -H "Content-Type: application/json" -H "X-User-Email: USER_EMAIL" -H "X-User-Token: USER_AUTH_TOKEN" -H "X-Api-Token: SITE_API_TOKEN"` 

Response: 

`{
  "id":28,
  "name":"updated theme",
  "created_at":"2020-09-17T11:11:15.153Z",
  "updated_at":"2020-09-17T11:28:08.552Z",
  "default":false,
  "site_id":23
}` 

***

### ThemeFile

**GET** `/api/v1/theme_files/generate_robot`

Description: Generates a Robot ThemeFile 

Additional required params: "theme_id" 

Example: 

`curl -X GET https://demo.malbec365.com/api/v1/theme_files/generate_robot -H "Content-Type: application/json" -H "X-User-Email: USER_EMAIL" -H "X-User-Token: USER_AUTH_TOKEN" -H "X-Api-Token: SITE_API_TOKEN" -d '{"theme_id":"THEME_ID"}'`

Response: 

`{
  "content":"ROBOT_CONTENT_HERE",
  "id":1272,
  "theme_id":18,
  "ext":"txt",
  "name":"robot",
  "created_at":"2020-06-16T06:04:11.198Z",
  "updated_at":"2020-09-14T12:24:06.912Z",
  "global":true,
  "order":0,
  "compiled":null,
  "key":"NMqGfstLJwadOgtgTKTIVLsxgQtqLD"
}`

***

**GET** `/api/v1/theme_files/generate_sitemap`

Description: Generates a Sitemap ThemeFile 

Additional required params: "theme_id" 

Example: 

`curl -X GET https://demo.malbec365.com/api/v1/theme_files/generate_sitemap -H "Content-Type: application/json" -H "X-User-Email: USER_EMAIL" -H "X-User-Token: USER_AUTH_TOKEN" -H "X-Api-Token: SITE_API_TOKEN" -d '{"theme_id":"THEME_ID"}'`

Response: 

`{
  "content":"SITEMAP_CONTENT_HERE",
  "id":1273,
  "theme_id":18,
  "ext":"xml",
  "name":"sitemap",
  "created_at":"2020-06-16T06:04:11.223Z",
  "updated_at":"2020-09-17T11:58:04.100Z",
  "global":true,
  "order":0,
  "compiled":null,
  "key":null
}`

***

**GET** `/api/v1/theme_files/types`

Description: Returns all allowed ThemeFile types 

Example: 

`curl -X GET https://demo.malbec365.com/api/v1/theme_files/types -H "Content-Type: application/json" -H "X-User-Email: USER_EMAIL" -H "X-User-Token: USER_AUTH_TOKEN" -H "X-Api-Token: SITE_API_TOKEN"` 

Response: 

`{
  "types":[
    "Asset",
    "Config",
    "Javascript",
    "Layout",
    "Section",
    "Snippet",
    "Stylesheet",
    "Template"
  ]
}`

***

**GET** `/api/v1/theme_files`

Description: Returns all ThemeFiles 

Additional optional params: "theme_id", "type" 

Example: 

Returns all ThemeFiles from Site: 

`curl -X GET https://demo.malbec365.com/api/v1/theme_files/types -H "Content-Type: application/json" -H "X-User-Email: USER_EMAIL" -H "X-User-Token: USER_AUTH_TOKEN" -H "X-Api-Token: SITE_API_TOKEN"`

Returns all ThemeFiles under Theme: 

`curl -X GET https://demo.malbec365.com/api/v1/theme_files/types -H "Content-Type: application/json" -H "X-User-Email: USER_EMAIL" -H "X-User-Token: USER_AUTH_TOKEN" -H "X-Api-Token: SITE_API_TOKEN" -d '{"theme_id":"THEME_ID"}'`

Returns all ThemeFiles with Type: 

`curl -X GET https://demo.malbec365.com/api/v1/theme_files/types -H "Content-Type: application/json" -H "X-User-Email: USER_EMAIL" -H "X-User-Token: USER_AUTH_TOKEN" -H "X-Api-Token: SITE_API_TOKEN" -d '{"type":"THEME_FILE_TYPE"}'` 

Response: 

`{
  "theme_files":[
    {
      "id":1272,
      "theme_id":18,
      "name":"robot",
      "created_at":"2020-06-16T06:04:11.198Z",
      "updated_at":"2020-09-14T12:24:06.912Z",
      "content":"ROBOT_CONTENT_HERE",
      "global":true,
      "order":0,
      "compiled":null,
      "ext":"txt",
      "key":"NMqGfstLJwadOgtgTKTIVLsxgQtqLD"
    }
  ]
}`

***

**POST** `/api/v1/theme_files`

Description: Creates a ThemeFile 

Additional required params: "theme_id", "type" 

Allowed params for creating: "name", "content", "global", "order", "ext", "key" 

Example: 

`curl -X POST https://demo.malbec365.com/api/v1/theme_files -H "Content-Type: application/json" -H "X-User-Email: USER_EMAIL" -H "X-User-Token: USER_AUTH_TOKEN" -H "X-Api-Token: SITE_API_TOKEN" -d '{"name":"test-section", "content":"test content", "ext":"liquid", "theme_id":"THEME_ID", "type":"THEME_FILE_TYPE"}'`

Response: 

`{
  "id":1425,
  "theme_id":18,
  "name":"test-section",
  "created_at":"2020-09-17T13:02:26.862Z",
  "updated_at":"2020-09-17T13:02:26.862Z",
  "content":"test content",
  "global":true,
  "order":0,
  "compiled":null,
  "ext":"liquid",
  "key":null
}`

***

**GET** `/api/v1/theme_files/:id`

Description: Returns a specific ThemeFile 

Example: 

`curl -X GET https://demo.malbec365.com/api/v1/theme_files/1425 -H "Content-Type: application/json" -H "X-User-Email: USER_EMAIL" -H "X-User-Token: USER_AUTH_TOKEN" -H "X-Api-Token: SITE_API_TOKEN"`

Response: 

`{
  "id":1425,
  "theme_id":18,
  "name":"test-section",
  "created_at":"2020-09-17T13:02:26.862Z",
  "updated_at":"2020-09-17T13:02:26.862Z",
  "content":"test content",
  "global":true,
  "order":0,
  "compiled":null,
  "ext":"liquid",
  "key":null
}`

***

**PATCH** `/api/v1/theme_files/:id`

**PUT** `/api/v1/theme_files/:id`

Description: Updates a specific ThemeFile 

Allowed params for updating: "name", "content" 

Example: 

`curl -X PATCH https://demo.malbec365.com/api/v1/theme_files/1425 -H "Content-Type: application/json" -H "X-User-Email: USER_EMAIL" -H "X-User-Token: USER_AUTH_TOKEN" -H "X-Api-Token: SITE_API_TOKEN" -d '{"name":"edit-section"}'`

Response: 

`{
  "id":1425,
  "name":"edit-section",
  "theme_id":18,
  "ext":"liquid",
  "content":"test content",
  "created_at":"2020-09-17T13:02:26.862Z",
  "updated_at":"2020-09-17T13:11:57.760Z",
  "global":true,
  "order":0,
  "compiled":null,
  "key":null
}`

***

**DELETE** `/api/v1/theme_files/:id`

Description: Deletes a specific ThemeFile 

Example: 

`curl -X DELETE https://demo.malbec365.com/api/v1/theme_files/1425 -H "Content-Type: application/json" -H "X-User-Email: USER_EMAIL" -H "X-User-Token: USER_AUTH_TOKEN" -H "X-Api-Token: SITE_API_TOKEN"`

Response: 

`{
  "id":1425,
  "theme_id":18,
  "name":"edit-section",
  "created_at":"2020-09-17T13:02:26.862Z",
  "updated_at":"2020-09-17T13:11:57.760Z",
  "content":"test-content",
  "global":true,
  "order":0,
  "compiled":null,
  "ext":"liquid",
  "key":null
}`

***

### Error Responses

**"You need to sign in or sign up before continuing."**

* Requires the X-User-Email and X-User-Token" for every requests


**"Site not found."**

* Requires a valid subdomain for the request


**"Site Api Token is missing."**

* Requires the X-Api-Token in the header


**"Invalid Site Api Token."**

* The subdomain in your request did not match the X-Api-Token


**"Theme not found."**

* Theme :id supplied is not found

* If you have access to multiple Sites, make sure you provided the correct X-Api-Token in which the Theme :id is on


**"ThemeFile needs a theme_id."**

* Requires "theme_id"


**"ThemeFile needs a name."**

* Requires "name"


**"ThemeFile needs a type."**

* Requires "type"

* If you have supplied "type", make sure it is among the allowed types


**"ThemeFile an ext."**

* Requires "ext"

* If you have supplied "ext", make sure it is among the allowed extensions


**"Sitemap/Robot generation needs a theme_id."**

* Requires "theme_id"


**"ThemeFile not found."**

* ThemeFile :id supplied is not found

* If you have access to multiple Sites, make sure you provided the correct X-Api-Token in which the ThemeFile :id is on


**"A similar ThemeFile already exist with the same name/type/ext."**

* Unable to create/update for a similar ThemeFile exist




## Important Notes
* Code your page and post content in an IDE. The TinyMCE editor that is used for posts and pages is about the best it can be for an online editor but it has its limitations. I suggest code page and post content in an IDE you are comfortable with and copying it over. 
* If the TinyMCE editor menu fails, refresh the page. It's a known issue. 
* If you click on a theme file that is already open you may have to close both versions and reopen it. 
* Be sure to close all theme files and reopen each day. I don't think others will be working on but it they do you need a fresh copy. 
* Code each page and section for mobile first. Please do not code the site that isn't mobile ready. If someone has to tell you to go back and make the site mobile friendly, they you did it wrong. 

## What to Avoid 
[You can see list of things to avoid when developing theme here.](https://github.com/carlosrev/rev365/wiki/What-to-Avoid-in-Theme-Development)









