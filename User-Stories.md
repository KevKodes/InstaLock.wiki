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


