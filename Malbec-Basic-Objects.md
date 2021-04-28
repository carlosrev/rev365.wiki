| COMPONENT | SECTION | CODE | DESCRIPTION |
| --- | --- | --- | --- | 
| Universal |  |{{ content_for_layout }}| This will show templates settings from page and post.| 
| Creating template for the first time | Page l Template | {{ page.content }} {{ posts.content }} |You must add a prefix for specific page, post or blog template to show in template drowpdown menu| 
| Other objects | Page l Template | {{ page.slug }} | Page URL | 
| | | {{ page.content }} | Page main content | 
| | | {{ page.title }} | Page Title | 
| | | {{ page.sub_title }} | Page Subtitle | 
| Uploading Image | Post l Content | Content > Posts > Edit Post > Image > Upload Image Content > Posts > Edit Post > Insert > Image > Upload Media>New Image| | 
| Adding Image in content | Post l Content | Content > Posts > Edit Post > Insert > Image > General Content > Posts > Edit Post > Tools > Source Code Content > Posts > Edit Post > Image > Select Image | | 
| Add Form | Form l Main | Forms > New Form | | 
| Apply Form | Page l Content | {% form subscription %} | Where "subscripton" is form name placed in Content > Page > Edit Page | 
| Add JS | Assets l Edit Code | Theme > Edit Code > Assets > Add new Asset | | 
| Apply JS | Layout l Edit Code | {{ 'sample_js.js' l assets_url l javascript_tag: "defer" }} | Where "sample_js.js" is JS name placed in Theme > Edit Code > Layout > theme.liquid > head   Note : The "defer" attribute is a boolean attribute. When present, it specifies that the script is executed when the page has finished parsing."| 
| Add CSS | Assets l Edit Code | Theme > Edit Code > Assets > Add new Asset | | 
| Apply CSS | Layout l Edit Code | {{ 'sample_style.css' l assets_url l stylesheet_tag }} | Where "sample_style.css" is CSS name placed in Theme > Edit Code > Layout > theme.liquid > head | 
| Add Menu | Menus l Main | Menus > New Menu | | 
| Apply Menu | Page l Content | {% menu sample_menu %} | Where "sample_menu" is menu name placed in Content > Page > Edit Page | 
| Upload Document | Documents l Main | Documents > New Document | | 