# HTML
* `GET/StaticPagesController#root`

# API Endpoints

### `users`
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `videos`  
* `GET /api/videos/` - get all videos
* `GET /api/videos/${video_id}` - show the specific video

### `artists`
* `GET /api/seasons/:video_id` - show all seasons for show
* `GET /api/seasons/:id` - show specific season

### `genres`
* `GET /api/genres/${genre_id}/videos` - get videos by genre

### `my_list_items`	      
* `POST /api/my_list_item` - add a video to the user's list
* `DELETE /api/my_list/${video_id}` - delete specified video from user's list