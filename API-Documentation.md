# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Reviews/Comments

* A logged in user may delete one of their own Reviews/Comments, removing it from the list of visible Reviews/Comments without causing a refresh/redirect.

  * `DELETE /api/reviews/:id`

## Collections

* A logged in user can create a new collection without causing a refresh/redirect.
  
  * `POST /api/collections`

* A logged in user can add or remove a recipe from a collection without causing a refresh/redirect.
  
  * `POST /api/recipecollections`
  * `DELETE /api/recipecollections/:id`

## Search box

* Users can search recipes by keyword in search box without causing a refresh/redirect.

  * `GET /api/recipes`

## Sorting recipes (bonus)

* A logged in user can sort recipes in different ways without causing a refresh/redirect.

  * `GET /api/recipes`