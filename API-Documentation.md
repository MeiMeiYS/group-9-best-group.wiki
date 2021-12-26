# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Reviews/Comments

* A logged in user may post, view, and delete one of their own Reviews/Comments, adding and removing it from the list of visible Reviews/Comments without causing a refresh/redirect.

  * `POST /api/reviews`
  * `GET /api/reviews/:id`
  * `DELETE /api/reviews/:id`

## Collections

* A logged in user can create a new collection without causing a refresh/redirect.
  
  * `POST /api/collections`

* A logged in user can add or remove a recipe from a collection without causing a refresh/redirect.
  
  * `POST /api/recipecollections`
  * `DELETE /api/recipecollections/q=recipeId:id;collectionId:id`

## Cooked or Will Cook 

* Users can mark or unmark a recipe as "Cooked" or "Will Cook" without causing a refresh/redirect. 

  * `POST /api/recipes/:id/cooked`
  * `POST /api/recipes/:id/will-cook`
  * `PUT /api/recipes/:id/cooked`
  * `PUT /api/recipes/:id/will-cook`
  * `DELETE /api/recipes/:id/cooked`
  * `DELETE /api/recipes/:id/will-cook`

## Search box (bonus)

* Users can search recipes by keyword in search box without causing a refresh/redirect.

  * `GET /api/recipes`

## Sorting recipes (bonus)

* A logged in user can sort recipes in different ways without causing a refresh/redirect.

  * `GET /api/recipes`

