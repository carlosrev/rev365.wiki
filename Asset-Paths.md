Avoiding hard coded urls and paths is important to make development go more smoothly and to guarantee you always get the proper results. You should never hard code any url. Malbec has filters that will out put image urls for you. [Here is a reference Tags and Filters](https://github.com/carlosrev/rev365/wiki/Useful-Malbec-Code-Snippets)
### For images please use the image_tag and image_url filters.
```
{{ 'image_name.png' | image_url | image_tag }}
```
or
```
{{ 'external_url/image_name.png' | image_tag }}
```
or
```
<img src='{{ 'image_name.png' | image_url }} />
```

***
### For docs use the doc_url tag
```
{{ 'doc_name.ext' | doc_url }}
```
For fonts use the font_url tag
```
{{ 'font_name.ext' | font_url }}
```

***

### For style sheets
```
{{ 'style.css' | asset_url | stylesheet_tag }}
```
or
```
{{ 'external_url/style.css' | stylesheet_tag }}
```

***

### For JS
```
{{ 'js.js' | asset_url | javascript_tag }}
```
or
```
{{ 'external_url/js.js'  | javascript_tag }}
```

