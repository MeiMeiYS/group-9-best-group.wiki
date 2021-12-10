# **Database Schema**
## `Roles`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| name        | string    | not null, unique          |

* index on `email, unique: true`

## `Images`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| url         | url       | not null              |


## `TagCategories`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| name          | string    | not null, unique      |

* index on `name, unique: true`

## `Tags`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| name          | string    | not null, unique               |
| tagCategoryId | integer   | not null                       |

* tagCategoryId references tagCategory table

## `StatusTypes`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| type          | string    | not null, unique               |

* index on `type, unique: true`

## `Ingredients`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| name          | string    | not null, unique               |

* index on `name, unique: true`

## `Measurements`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| type          | string    | not null, unique               |

* index on `type, unique: true`

## `UserRoles`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| userId        | integer   | not null, unique               |
| roleId        | integer   | not null                       |

* index on `userId, unique: true`
* userId references users table
* roleId references roles table

## `Users`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| userName      | string    | not null, unique               |
| password      | string    | not null                       |
| email         | string    | not null, unique               |
| imageId       | integer   |                                |

* index on `userName, unique: true`
* index on `email, unique: true`
* imageId references images table

## `Collections`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| name          | string    | not null, unique               |
| userId        | integer   | not null                       |

* index on `name, unique: true`
* userId references users table

## `Recipes`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| name          | string    | not null                       |
| userId        | integer   | not null                       |
| steps         | string    | not null                       |
| imageId       | integer   |                                |

* userId references users table
* imageId references images table

## `RecipeCollections`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| recipeId      | integer   | not null                       |
| collectionId  | integer   | not null                       |

* recipeId references recipes table
* collectionId references collections table

## `Reviews`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| userId        | integer   | not null                       |
| recipeId      | integer   | not null                       |
| review        | string    | not null                       |
| imageId       | integer   |                                |
| rating        | integer   | not null                       |

* userId references users table
* recipeId references recipes table
* imageId references images table

## `RecipeTags`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| tagId         | integer   | not null                       |
| recipeId      | integer   | not null                       |

* tagId references tags table

## `RecipeStatus`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| userId        | integer   | not null                       |
| recipeId      | integer   | not null                       |
| statusId      | integer   | not null                       |

* userId references users table
* recipeId references recipes table
* statusId references statuses table

## `RecipeIngredients`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| recipeId      | integer   | not null                       |
| ingredientId  | integer   | not null                       |
| quantity      | numeric   | not null                       |
| measurementId | integer   | not null                       |

* recipeId references recipes table
* ingredientId references ingredients table
* measurementId references measurements table