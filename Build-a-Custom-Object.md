Build a custom object. 
1. In the left admin menu there is a link to Objects. You may have to create multiple objects for different types of landing pages (Home Delivery, Office Delivery)
2. Click the New Object button
3. Give it a name (Landing Pages, or Home Delivery or Office Delivery). This will show up in the menu.
4. Give it a slug. Not sure what a good slug would be. If you have two objects home and office it could be just home and office This will be part of the URL. https://websitename.com/home/landing_page_slug or https://websitename.com/office/landing_page_slug
5. Give it a list and show template prefix. For the list maybe landing_pages. For the show landing_page
6. Create each element of the landing page. This will need to be the user editable parts of the page. Landing pages will share a lot of content and we don't want to have copy over duplicate content for every page. The common parts of the page could be in the template. Get with Bobby to figure out what content on the page is shared. 
7. Save your object. This will create a new menu item in the left menu if you have the "Show in menu" checkbox checked
8. Go to Themes -> edit code
9. Create your two templates in templates (landing_pages.liquid, and landing_page.liquid)
10. Code that template in the design your were provided. The items of the object can be accessed like {{ show_template_prefix.item_name }}. So if you set the show template prefix to home_office and you had an item named city you would access that in your liquid template like {{ home_office.city }}