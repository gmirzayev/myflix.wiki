## HTML
* `GET /` - `StaticPagesController#root`

## API Endpoints
`users`
<br>
* `GET /api/users/:id` - returns info for user account
<br>
* `POST /api/users` - create new user account
<br>
* `PATCH /api/users/:id` - edit user account info

`session`
<br>
* `POST /api/session` - sign in
<br>
* `DELETE /api/session` - sign out

`profiles`
<br>
* `GET /api/users/:id/profiles` - returns all profiles belonging to user
<br>
* `GET /api/users/:id/profile/:id` - returns info for profile
<br>
* `POST /api/users/:id/profiles` - create a new profile
<br>
* `PATCH /api/users/:id/profile/:id` - update profile
<br>
* `DELETE /api/users/:id/profile/:id` - delete profile

`content`
<br>
* `GET /api/contents` - returns all content
<br>
* `GET /api/content/:id` - returns specific content

`video`
<br>
* `GET /api/content/:id/videos` - returns all videos of content
<br>
* `GET /api/content/:id/video/:id` - returns specific video of content

`likes`
<br>
* `POST /api/likes` - create a like on content by passing in profile_id and content_id
<br>
* `DELETE /api/likes/:id` - delete a like on content

`list`
<br>
* `GET /api/profiles/:id/lists` - return list for profile
<br>
* `POST /api/profiles/:id/lists` - add content to list
<br>
* `DELETE /api/profiles/:id/lists/:id` - delete content from list
