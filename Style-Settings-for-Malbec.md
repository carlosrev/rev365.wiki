Malbec has settings that a user can change in a theme. They can be anything on the site that you want. They are saved as JSON or a key value pair in a `settings.json` file. 

I have pasted an example below. No need to fully understand it. 
Under the current you will notice things like.`"color_text": "#000000",`
* The color_text part is the key and can be anything you want. 
* In this case it represents the default color of the site. You could just as easily done. `"default_text_color": "#000000",`
* This value can and should be used by the theme developer in their CSS. 

If a style guide is provided, it would be helpful if it was in a format of key value pairs. It could be as simple the below example. 

`color_text = #000000`
`color_body_text = #000000`
`color_button_text = #557b97`

These settings rely on the proper schema to be set by the theme developer. The settings in the example settings file will be loaded in the default theme along with a few more maybe. 

The easiest approach would be to use the keys as is since the schema for those settings will already be set up. 

```json
{
  "current": {
    "color_text": "#000000",
    "color_body_text": "#000000",
    "color_button": "#557b97",
    "color_button_text": "#fff",
    "color_small_button_text_border": "#58A24A",
    "color_text_field_text": "#4B535C",
    "color_text_field_border": "#E2E2E2",
    "color_text_field": "#4B535C",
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
        "name": "header",
        "settings": {
          "align_logo": "left",
          "logo": "no_man.jpg",
          "logo_max_width": "100",
          "main_linklist": "3",
          "message": "true",
          "home_page_only": "false",
          "message_text": "Announce something here",
          "message_link": "",
          "color_bg": "#004F78",
          "color_text": "#FFFFFF"
        }
      },
      "footer": {
        "type": "footer",
        "name": "footer",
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
      },
      "rich-text": {
        "type": "rich-text",
        "name": "rich text",
        "settings": {
          "full_width": null,
          "section_title": "Talk about your brand",
          "text": "<p>Use this text to share information about your brand with your customers. Describe a product, share announcements, or welcome customers to your store.</p>",
          "text_size": "medium"
        }
      },
      "hero": {
        "type": "hero",
        "name": "image with text overlay",
        "settings": {
          "image": "",
          "alignment": "center",
          "hero_layout": "full_width",
          "hero_size": "medium",
          "text_size": "medium",
          "title": "Image with text overlay",
          "text": "<p>Use overlay text to give your customers insight into your brand. Select imagery and text that relates to your style and story.</p>",
          "button_label": "",
          "button_link": ""
        }
      },
      "image-bar": {
        "type": "image-bar",
        "name": "gallery",
        "settings": {
          "section_height": "medium"
        },
        "blocks": {
          "image": {
            "type": "image",
            "settings": {
              "image": null,
              "alignment": "center",
              "link": null,
              "cta_label": null
            }
          }
        },
        "block_order": [
          "image"
        ]
      }
    },
    "content_for_index": [
      "hero",
      "rich-text"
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
          "name": "header",
          "type": null,
          "settings": {
            "align_logo": "left",
            "logo": null,
            "logo_max_width": 100,
            "main_linklist": "3",
            "message": false,
            "home_page_only": true,
            "message_text": "Announce something here",
            "message_link": null,
            "color_bg": "#004F78",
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
        },
        "rich-text": {
          "type": "rich-text",
          "name": "rich text",
          "settings": {
            "full_width": null,
            "section_title": "Talk about your brand",
            "text": "<p>Use this text to share information about your brand with your customers. Describe a product, share announcements, or welcome customers to your store.</p>",
            "text_size": "medium"
          }
        },
        "hero": {
          "type": "hero",
          "name": "image with text overlay",
          "settings": {
            "image": null,
            "alignment": "center",
            "hero_layout": "full_width",
            "hero_size": "medium",
            "text_size": "medium",
            "title": "Image with text overlay",
            "text": "<p>Use overlay text to give your customers insight into your brand. Select imagery and text that relates to your style and story.</p>",
            "button_label": null,
            "button_link": null
          }
        },
        "image-bar": {
          "type": "gallery",
          "settings": {
            "section_height": "medium"
          },
          "blocks": {
            "image": {
              "type": "image",
              "name": "image",
              "settings": {
                "image": null,
                "alignment": "center",
                "link": null,
                "cta_label": null
              }
            }
          },
          "block_order": [
            "image"
          ]
        }
      },
      "content_for_index": [
        "hero",
        "rich-text"
      ]
    }
  }
}
```




