# Backend Routes

## HTML
* `GET` - StaticPagesController#root

## users
* `POST` - /api/users - `create`
* `GET` - /api/users/:id - `show`

## session
* `POST` - /api/session - `create`
* `DELETE` - /api/session - `destroy`

## tracks
* `POST` - /api/tracks - `create`
* `GET` - /api/tracks - `index`
* `GET` - /api/tracks/:id - `show`
* `PATCH` - /api/tracks/:id - `edit`
* `DELETE` - /api/tracks/:id - `destroy`

## comments
* `POST` - /api/tracks/:id/comment - `create`
* `PATCH` - /api/tracks/:id/comment - `edit`
* `DELETE` - /api/tracks/:id/comment - `destroy`

## likes
* `POST` - /api/tracks/:id/like `create`
* `DELETE` - /api/tracks/:id/like `destroy`

