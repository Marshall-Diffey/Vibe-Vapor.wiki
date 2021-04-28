#User-facing routes
## /login
### Log in page
This page displays a log in form
* GET /login
* POST /login

## /signup
This page displays a signup form.

### Sign up page
* GET /signup
* POST /signup

## /
This page displays the twenty most recent VibeVapor songs with the users that posted them, as well as a navigation bar with a profile button and login/signup or logout buttons. Logged in users can comment on the songs on this page.
* GET /
* GET /songs/:id
* GET /songs/new

## /profile
This page displays the user's profile picture, header picture, and all of the songs they have posted.
* GET /songs/new
* GET /songs/:id

## /songs/:id
This page displays a specific song with any comments made on the song. 
* POST /comments
* PUT /comments/:id
* DELETE /comments/:id

## /songs/new 
This page allows a user to upload song files and add cover art with the post. 
* POST /songs
