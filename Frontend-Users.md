## Frontend User Feature

** Each Site has an option to allow frontend users (Sign in and Sign up). **

***

### Requirements to enable

* on `/admin/sites/:id/edit` page, there's a checkbox `Allow Frontend Users?`.
* and on `/admin/theme_files` page, under Snippets there's a `Generate frontend snippets` link. Clicking this will generate 3 liquid Snippets: `user-signin.liquid`, `user-signup.liquid` and `user-signout.liquid`.

**Note:** 
If the checkbox is not checked or the Site doesn't have the frontend snippets, then when a frontend user tries to access `/sign_in` or `/sign_up` pages, they'd just be redirected to the home page of the Site.


### URL

Once enabled, these urls will be accessible:

**Sign In**
ex: `https://demo.malbec365.com/sign_in`

**Sign Up**
ex: `https://demo.malbec365.com/sign_up`


### The Generated Snippets content

Theme devs can customize the look/style of these snippets as long as the required action, method, href and elements are present.


**user-signin.liquid**

Required:

* `{{ frontend_user_error }}` *(Theme devs can wrap this with any element they'd want to use for displaying form errors.)*

* `<form action='/sign_in' method='post'>`

* `<input type='hidden' name='authenticity_token' id='authenticity_token' value='{{ form_authenticity_token }}' />`

* `<input type='email' name='user[email]' id='user_email' required />`

* `<input type='password' name='user[password]' id='user_password' required />`

* `<input type='submit' name='commit' value='Sign in' />` *(Theme devs can change the value to "Login" or any word string they'd want to use related to signing in.)*

* `<a href='/users/password/new'>Forgot password?</a>`


**user-signup.liquid**

Required:

* `{{ frontend_user_error }}` *(Theme devs can wrap this with any element they'd want to use for displaying form errors.)*

* `<form action='/users' method='post'>`

* `<input type='hidden' name='authenticity_token' id='authenticity_token' value='{{ form_authenticity_token }}' />`

* `<input type='email' name='user[email]' id='user_email' required />`

* `<input type='password' name='user[password]' id='user_password' required />`

* `<input type='password' name='user[password_confirmation]' id='user_password_confirmation' required />`

* `<input type='submit' name='commit' value='Sign up' />` *(Theme devs can change the value to "Submit" or any word string they'd want to use related to signing up.)*


Optional: *(Signing up doesn't require the frontend user's first name or last name. It is up to the need of the client if they'd want to include the names in the sign up form)*

* `<input type='text' name='user[first_name]' id='user_first_name' />`

* `<input type='text' name='user[last_name]' id='user_last_name' />`


**user-signout.liquid**

Required:

    {% if current_user == '' %}
      <a href="/sign_in">Sign in</a> | <a href="/sign_up">Sign up</a>
    {% else %}
      Hello {{ current_user }}! | <a href="/sign_out" data-method="delete">Sign out</a>
    {% endif %}

*The entire if/else block is required. However, Theme devs can style up the links, and/or modify the words in the link and the greeting.*


### Usage

**For Sign in and Sign up**
Theme dev would place this: `{{ signin_signup }}` on `theme.liquid` and position the location where they'd want the Sign in form or Sign up form to render.

**For Sign out**
Theme dev would place this: `{% include user-signout %}` on the location they'd want the Sign In/Sign up links (if not signed in) or Sign Out link (if signed in) to appear.

