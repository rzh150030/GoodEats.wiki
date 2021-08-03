## recipes
- `GET /api/recipes/user/:id` - get all user's recipes
- `GET /api/recipes/:id` - get a specific recipe along with its details
- `POST /api/recipes/create` - create new recipe
- `PATCH /api/recipes/edit/:id` - create, update, delete ingredients, directions, and name in recipe
- `DELETE /api/recipes/:id` - delete a recipe and all it's associated contents
## favorites
- `GET /api/favorites/:id` - get all user's favorited recipes
- `POST /api/favorites/favor/:id` - favorite a recipe
- `DELETE /api/favorites/delete/:id` - unfavorite a recipe
- `GET /api/favorites/recipe/:id` - get favorite status of current recipe
## categories
- `GET /api/categories` - get all categories
- `GET /api/categories/:id/recipes` - get all recipes in a certain category
## ratings
- `GET /api/ratings/:id` - get all ratings for a recipe
- `POST /api/ratings/create/:id` - create a rating for a recipe
## reviews
- `GET /api/reviews/:id` - get all reviews for a recipe
- `POST /api/reviews/create/:id` - create a review for a recipe
- `DELETE /api/reviews/delete/:id` - delete a recipe's review 
- `PUT /api/reviews/update/:id` - edit a recipe's review
