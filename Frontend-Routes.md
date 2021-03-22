## User-facing routes

### `/` 
Splash page
Shows buttons linking to signup and login pages.

### `/login`
Route showing a form for user login.

### `/signup`
Route showing a form for new users sign up.

### `/` (When user is authenticated)
Route displaying a user's personal feed.
Page displayed as a single column infinite scroll with captions and comments attached to photos.
User must be authenticated to access. Shows a feed of posts from only people the user follows.

### `/discovery` 
Feed with photos from all users for finding new people to follow.
Page is displayed as a tiled view of photos.

### `/upload`
Route for the logged in user to upload a new post.

### `/:username`
Route that displays a user's profile.
Page is displayed as a tiled view of photos.

