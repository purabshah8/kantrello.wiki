# Backend Routes

## HTML

`GET /` `static_pages#root`

## API Endpoints

### `users`

* `POST /api/users` - create new user
* `PATCH /api/users/:id` - modify user
* `DELETE /api/users/:id` - delete user

### `session`

* `POST /api/session` - login

* `DELETE /api/session` - logout

### `boards`

* `GET /api/users/:user_id/boards` - get boards for user

* `POST /api/boards/:id` - create new board

* `PATCH /api/boards/:id` - update board

* `DELETE /api/boards/:id` - delete board

### `lists`

* `POST /api/boards/:board_id/lists` - create list belonging to the board

* `PATCH /api/boards/:board_id/lists/:id` - edit list

* `DELETE /api/boards/:board_id/lists/:id` - delete list

### `cards`

* `GET /api/boards/:board_id/lists/:list_id/cards` - get all cards for a list within a board

* `POST /api/boards/:board_id/lists/:list_id/cards` - create new card

* `GET /api/cards/:id` - get card info

* `PATCH /api/cards/:id` - edit card

* `DELETE /api/users/cards/:id` - delete card

### `comments`

* `POST /api/cards/:card_id/comments` - create card comment

* `DELELTE /api/comments/:id` - delete comment