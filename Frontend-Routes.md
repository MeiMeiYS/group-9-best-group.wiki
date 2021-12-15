# **Database Schema**

## `/`
### Home page
This page displays a search bar, login/signup or logout buttons, navigation bar with links to navigate the site, as well as the nine highest rating recipes.
* GET `/`

## `/users/login`
### Log in page
This page displays a log in form.
* GET `/users/login`
* POST `/users/login`

## `/users/signup`
### Sign up page
This page displays a signup form.
* GET `/users/signup`
* POST `/users/signup`

## `/recipes/new`
### Form for new recipe
This page displays a form with which a logged in user can create a new recipe, a logout button, as well as a navigation bar with links to navigate the site
* GET `/recipes/new`

## `/recipes`
### Recipes
This page displays 9 newest recipes, login/signup or logout buttons, navigation bar with links to navigate the site, as well as a button for logged in user to create new recipe.
* GET `/recipes`
* POST `/recipes`

## `/recipes/:id`
### Recipe details
This page displays a specific recipe details, login/signup or logout buttons, navigation bar with links to navigate the site, as well as buttons for logged in user to add this specific recipe to user's collection or give a state for this recipe. If user is the owner of this recipe, there will be a edit button on this page.
* GET `/recipes/:id`
* PUT `/recipes/:id`
* DELETE `/recipes/:id`

## `/recipes/:id/edit`
### Recipe details
This page displays a form with which a logged in user can edit their previous created recipe, delete this recipe, a logout button, as well as a navigation bar with links to navigate the site
* GET `/recipes/:id/edit`


## `/users/:id`
### User info and collections
A logged in user can view their own profile image and collections at this page, user can also manage their own collection here.
* GET /users/:id

## `/users/:id/edit`
### A logged in user can upload, update, and/or delete their own user icon image at this page.
* GET /users/:id/edit
* POST /users/:id/image/new
* PUT /users/:id/image/edit
* DELETE /users/:id/image/delete




