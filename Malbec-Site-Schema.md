A brief explanation of the site schema. 
* You can find it in `Config -> schema.json` on your site in Malbec. 
* This file defines how the form fields should be displayed for the settings in the visual editor. 

It is divided up into sections. 
* The first one is named "Color". 
* Under the section name there are settings. 
* Each setting represents a field that the visual editor will display to the user. 

The first setting is of type color. 
* This tells the visual editor to show the user a color picker. 
* The id corresponds to a key in the `settings.json` file. 

Please look over the message posted right before this one Style settings for Malbec - REV HQ. * The label defines the label on the field. 
* This needs to be descriptive enough that the user knows what it is. 
* The next value is the default value of the key. 

https://drive.google.com/file/d/1Ve1yN4QdEdbZGDdHG5rtTNH9YbJ2Jvd5/view?usp=sharing
https://drive.google.com/file/d/1jcQkjyBVLDEIaYhMUq37C5xQ3g1S3Zyh/view?usp=sharing


```json
[
  {
    "name": "theme_info",
    "theme_name": "Debut",
    "theme_author": "Malbec",
    "theme_version": "1.0",
    "theme_documentation_url": "",
    "theme_support_url": ""
  },
  {
    "name": "Colors",
    "settings": [
      {
        "type": "header",
        "content": "Text"
      },
      {
        "type": "color",
        "id": "color_text",
        "label": "Headings and links",
        "default": "#3d4246"
      },
      {
        "type": "color",
        "id": "color_body_text",
        "label": "Body text",
        "default": "#69727b"
      },
      {
        "type": "header",
        "content": "Buttons"
      },
      {
        "type": "color",
        "id": "color_button",
        "label": "Primary buttons",
        "default": "#557B97"
      },
      {
        "type": "color",
        "id": "color_button_text",
        "label": "Primary labels",
        "default": "#fff"
      },
      {
        "type": "color",
        "id": "color_small_button_text_border",
        "label": "Secondary labels and borders",
        "default": "#3d4246"
      },
      {
        "type": "header",
        "content": "Form fields"
      },
      {
        "type": "color",
        "id": "color_text_field_text",
        "label": "Text",
        "default": "#000"
      },
      {
        "type": "color",
        "id": "color_text_field_border",
        "label": "Borders",
        "default": "#949494"
      },
      {
        "type": "color",
        "id": "color_text_field",
        "label": "Background",
        "default": "#fff"
      },
      {
        "type": "header",
        "content": "Image overlays"
      },
      {
        "type": "color",
        "id": "color_image_overlay_text",
        "label": "Text",
        "default": "#fff"
      },
      {
        "type": "color",
        "id": "color_image_overlay",
        "label": "Background",
        "default": "#3d4246"
      },
      {
        "type": "range",
        "id": "image_overlay_opacity",
        "label": "Opacity",
        "min": 0,
        "max": 100,
        "step": 1,
        "unit": "%",
        "default": 40
      },
      {
        "type": "header",
        "content": "Page"
      },
      {
        "type": "color",
        "id": "color_borders",
        "label": "Borders and lines",
        "default": "#e8e9eb"
      },
      {
        "type": "color",
        "id": "color_body_bg",
        "label": "Background",
        "default": "#fff"
      }
    ]
  },
  {
    "name": "Typography",
    "settings": [
      {
        "type": "header",
        "content": "Headings and buttons"
      },
      {
        "type": "font_picker",
        "id": "type_header_font",
        "label": "Font",
        "default": "work_sans_n6"
      },
      {
        "type": "range",
        "id": "type_header_base_size",
        "label": "Heading base size",
        "default": 26,
        "min": 20,
        "max": 36,
        "step": 1,
        "unit": "px"
      },
      {
        "type": "header",
        "content": "Body text"
      },
      {
        "type": "font_picker",
        "id": "type_base_font",
        "label": "Font",
        "default": "work_sans_n4"
      },
      {
        "type": "range",
        "id": "type_base_size",
        "label": "Base size",
        "default": 16,
        "min": 14,
        "max": 20,
        "step": 1,
        "unit": "px"
      },
      {
        "type": "checkbox",
        "id": "type_bold_product_titles",
        "label": "Bold product titles"
      }
    ]
  },
  {
    "name": "Social media",
    "settings": [
      {
        "type": "header",
        "content": "Social sharing image"
      },
      {
        "type": "image_picker",
        "id": "share_image",
        "label": "Image",
        "info": "Shown when sharing a link on social media. [Learn more](https:\/\/help.malbec.com\/manual\/using-themes\/troubleshooting\/showing-social-media-thumbnail-images\/) about image thumbnails."

      },
      {
        "type": "header",
        "content": "Social sharing options"
      },
      {
        "type": "checkbox",
        "id": "share_facebook",
        "label": "Share on Facebook",
        "default": true
      },
      {
        "type": "checkbox",
        "id": "share_twitter",
        "label": "Tweet on Twitter",
        "default": true
      },
      {
        "type": "checkbox",
        "id": "share_pinterest",
        "label": "Pin on Pinterest",
        "default": true
      },
      {
        "type": "header",
        "content": "Social accounts"
      },
      {
        "type": "text",
        "id": "social_twitter_link",
        "label": "Twitter",
        "info": "https:\/\/twitter.com\/malbec"
      },
      {
        "type": "text",
        "id": "social_facebook_link",
        "label": "Facebook",
        "info": "https:\/\/facebook.com\/malbec"
      },
      {
        "type": "text",
        "id": "social_pinterest_link",
        "label": "Pinterest",
        "info": "https:\/\/pinterest.com\/malbec"
      },
      {
        "type": "text",
        "id": "social_instagram_link",
        "label": "Instagram",
        "info": "http:\/\/instagram.com\/malbec"
      },
      {
        "type": "text",
        "id": "social_tumblr_link",
        "label": "Tumblr",
        "info": "http:\/\/malbec.tumblr.com"
      },
      {
        "type": "text",
        "id": "social_snapchat_link",
        "label": "Snapchat",
        "info": "https:\/\/www.snapchat.com\/add\/malbec"
      },
      {
        "type": "text",
        "id": "social_youtube_link",
        "label": "YouTube",
        "info": "https:\/\/www.youtube.com\/malbec"
      },
      {
        "type": "text",
        "id": "social_vimeo_link",
        "label": "Vimeo",
        "info": "https:\/\/vimeo.com\/malbec"
      }
    ]
  },
  {
    "name": "Favicon",
    "settings": [
      {
        "type": "image_picker",
        "id": "favicon",
        "label": "Favicon image",
        "info": "Will be scaled down to 32 x 32px"
      }
    ]
  },
  {
    "name": "Add to cart notification",
    "settings": [
      {
        "type": "checkbox",
        "id": "enable_ajax",
        "label": "Show notification when item is added to cart",
        "default": true
      }
    ]
  }
]
```