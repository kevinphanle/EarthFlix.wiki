# Backend Routes

## HTML
* `GET / static_pages#root`

## API Endpoints

### users
* `GET /api/users/:id` - returns the user information
* `POST /api/users` - sign up

### session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### videos
* `GET /api/videos/:id` - return video's information

### shows
* `GET /api/shows` - return all shows
* `GET /api/shows/:id` - return single show's information & episodes

## movies
* `GET /api/movies` - return all movies
* `GET /api/movies/:id` - return single movie's information

### genres
* `GET /api/genres/:id` - return genre information

### my_list
* `GET /api/my_list` - returns all videos on list
* `POST /api/my_list` - adds a video to list (creates)
* `PATCH /api/my_list/:id` - edit list (?)
* `DELETE /api/my_list/:id` - removes a video off list


