# User Story and Acceptance Criteria

## Login

As an unauthorized user, I want to be able to login to the website via a form, so that I can access my private information.

### Questions
* Will the user enter a username or an email address to login?
  * User will login via email and password
* What routes should we use for login?
  * User will login via `/` homepage or the `/login` route
* Where should the user be redirected after login?
  * User will be redirected to the ‘/’ homepage
* What happens if the user enters the wrong password?
  * Display the message Invalid Login.
* Should logging in use session-based or use token-based authentication?
  * We will use session based authentication for now

### Acceptance Criteria
* When I try to fill out the form with an invalid email or password combination and press Enter or press the "Login" button
  * Then at the bottom of the form, the user will be prompted a message explaining the error
* When I try to fill out the form with a valid email and password and press Enter or press the "Login" button
  * Then I will be directed to my home page

## Logout

As an authorized user, I want to be able to log out of the website by clicking a button in order to end my current session.

### Questions
* Where will the user who logs out be redirected?
  * A logged out user will be redirected to `/` homepage.
* When will the user be able to access website features?
  * As soon as the user either logs in or registers.
* How will the user know they are logged out after clicking the logout button?
  * The homepage will display a login button and contribution features will be disabled. 

### Acceptance Criteria

* Given that I'm a logged-out user and
  * When I'm on the `/` route
  * Then there will be a login and signup button that will redirect to the respective form

## Signup

As an unauthorized user, I want to be able to sign up for the website via a signup form, so that I can access the website.

### Questions
* What features are accessible to a user who is not logged in?
  * The user will have access to view the site but will be blocked from commenting, liking, following, or using profile features. 
* Will the user enter a username and an email address to signup?
  * Yes, the user will enter both. 
* Will we confirm their password during sign up?
  * Yes, their passwords will need to match
* What routes should we use for signup?
  * The route `/signup` will act as the sign up page
* Where should the user be redirected after signup?
  * The user will be redirected to `/` the homepage
* What happens if the user with the username or email already exists?
  * The user will be given a message explaining the username or email is already in use
* What happens if the user enters the wrong password confirmation?
  * The user will be prompted a message explaining the passwords do not match

### Acceptance Criteria
* Given that I'm a user who has not yet signed up and
  * When I'm on the `/` route
  * Then there will be a signup button that will redirect to a form with an email, username, and password field and a "Sign Up" button to submit the form.
* When I try to fill out the form with an email or username that already exists with a valid password and press Enter or press the "Sign Up" button
  * Then at the bottom of the form, I will see a message “User with that email or username already exists”.
* When I try to fill out the form with a valid email, username, and password and press Enter or press the "Sign Up" button
  * Then I will be redirected to the homepage at the `/` route.
* Given that I am a user that just signed up
  * When I refresh the homepage at the `/` route
  * Then I will still be logged in

## Demo User

As a first-time user who just wants to demo PhotoHaven, I want to be able to try out the site with a demo user login via a single button click on the login form, so that I can access the site without having to go through the trouble of creating a new account.

### Questions
* What features will the demo-user be able to access?
  * The demo-user will have access to everything. Their inputs will be posted as demo-user. 
### Acceptance Criteria
* When the Demo user tries to post a photo
  * Then photo, comments, and likes will be added to the database

## Discovery Feed

As an authorized user, I want to be able to see posts from all users that are made public, in order to find users I am interested in following. 

### Questions
* When the user logs in or signs up, will land on the discovery feed?
  * No, users will land on their personal feed 
  * but will have access to the discovery feed. 
* How will users be able to follow other users?
  * Users will be able to select a user by their username and
  * after being redirected to their profile page, they will be able to click a follow button.
* Will users be able to comment and/or like on posts in the discovery feed?
  * Yes, commenting or liking is enabled for all authorized users regardless of which feed they are in. 
* What comments are visible on each post?
  * All comments are visible and ordered by date created, newest shown first

### Acceptance Criteria
* When I comment on a user's post 
  * Then I will see my comment pop up at the top of the comment list
* When I like a user's post
  * Then the user's post's like section will increase by one

## Personal Feed

As an authorized user, I want to be able to see all the posts from my followers, so I can potentially comment and/or like their post 

### Questions
* Whose posts/photos will users see on their unique feed?
  * Users will only see posts from themselves and the people they follow. 
* What will the generic layout be for the feed?
  * The feed will be displayed via an infinite scroll

### Acceptance Criteria
* When I login, my feed's posts will be sorted by date & time posted
  * Then I can scroll through and choose posts to comment and/or like
* If I click on one of my follower's username on my feed
  * Then I will be redirected to that user's profile page


## Profile Feed

As an authorized user, I want to access my own posts so I can delete or vault my posts

### Questions
* Will users be able to rectify their posts?
  * No, users will not be able to update or edit their posts
* Will users be able to undo a deleted post?
  * No, all deleted posts will be permanently deleted
* Will users be able to un-vault a vaulted post?
  * Yes, users will be able to vault and un-vault freely

### Acceptance Criteria
* When I click on one of my posts on my profile feed
  * Then I will see a vault and delete button
* When I click on someone else post from their profile feed
  * Then I will not see a vault or delete button

## Followers
As an authorized user, I want to be able to follow a user I have found through the discovery page, search bar, or from another follower's page

### Questions:
* How would a user know that they have started following another user?
  * Their personal page would showcase the newly followed user's posts and
  * The followed user will be listed on the user's follower list 

### Acceptance Criteria:
* When I click on the followers or the following buttons on my profile page
  * Then a modal appears showing the list of people I am following or people following me respectively

## Comments

As an authorized user, I want to be able to comment on posts that interest me regardless if I am following the user or no 

### Questions
* Are there any restrictions to whose posts users can comment on?
  * No, all authorized users can comment on any post
* Are all comments visible on posts?
  * Yes, comments will be listed in order of creation, newer comments shown first 
* How many comments is allowed per user?
  * For now, unlimited comments per user

### Acceptance Criteria:
* When I comment on a post
  * then I will be able to write as much content as I like and
  * be able to see my comment appear at the top of the comment list

## Likes

As an authorized user, I want to be able to like posts that interest me regardless if I am following the user or not

### Questions
* How many times can a user like the same post?
  * Only once per user
* Can users unlike or dislike a post?
  * User can unlike their initial like but can not dislike a post
* Is there a limit to how many likes a post can have?
  * No, posts can an unlimited number of likes

### Acceptance Criteria:
* When I like a post
  * Then the like count will increase by one for the given post
  * And a unlike button will replace the like button
* When I unlike a post
  * Then the like count will decrease by one for the given post
  * And a like button will replace the unlike button


## Vault

As an authorized user, I want to be able to vault my posts from the start or at a later time to hide them from the public eye

### Questions
* Who can see vaulted posts?
  * Only the user who owns the post
* Where are the vaulted posts located?
  * They continue to live on the user's profile page

### Acceptance Criteria:
* When I vault a post 
  * Then it will be removed from public feeds
* When I click the vault button on my post
  * Then an un-vault button will replace the vault button

## Photos

As an authorized user, I want to be able to upload photos with a caption (post) so that I can express/present myself in any way I want

### Questions
* How will I be able to upload a photo?
  * In the navbar, there will be an upload button and
  * then a modal will appear to allow the user to select a photo from their local files
* Will I be able to add a caption to my photo?
  * Yes, before completely uploading a photo, there will be a section to add a caption and
  * then there will be a button to share (complete the post)
* Will I be able to update or change my photos after upload?
  * No, once a photo is uploaded, the only options are deleting or vaulting
* When finalizing a post, where will I be redirected to?
  * After completing an upload, you will be redirected to your `/personalfeed`

### Acceptance Criteria 
* When I want to upload a photo
  * then a modal will appear for me to select an image file
  * then I can finalize the post with a caption
* When I finish uploading a post
  * then I will be redirected to my personal feed to see my post at the top




