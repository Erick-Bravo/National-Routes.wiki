
## Login/Header
* As an unauthorized user, I want to be able to login to the website via a form, so that I can access my private information.

## Questions
- Will the user enter a username or an email address to login?
>  User will login via email and password
- What routes should we use for login?
>  User will login via "/login-in" route
- Where should the user be redirected after login?
>  User will be redirected to the "/routes"
- Will we allow OAuth authentication via a third party?
>  Not yet -- maybe in a future story
- What happens if the user doesn't exist yet?
>  Display the message Invalid Login :( please try again.
- What happens if the user enters the wrong password?
>  Display the message Invalid Login :( please try again.
- Should this story include allowing a user to reset their password?
>  Not yet -- maybe in a future story
- Should logging in use session-based or use token-based authentication?
>  We will use token-based auth for now

Acceptance Criteria
1. Given that I'm a logged-out user and
> Then there will be a login form with an email and password field and a "Login" button to submit the form in the header.

2. When I try to fill out the form with an invalid email and password combination and press Enter or press the "Login" button
> Then at the top of the form, I will see a red message Invalid Login :( please try again.

3. When I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button
> Then at the top of the form, I will see a red message Invalid Login :( please try again.

4. When I try to fill out the form with a valid email and password and press Enter or press the "Login" button
> Then I will be redirected to the homepage at the / route.

5. Given that I am a logged-in user
> When I refresh the homepage at the / route
> Then I will still be logged in


## Signup
As an **unauthorized user**, I want to be able to sign up for the website via a signup form, so that I can access National Routes.

Questions
- Will the user enter a username and an email address to signup?
> yes
- Will we confirm their password during signup?
> yes
- What routes should we use for signup?
> action="/sign-up"
- Where should the user be redirected after signup?
> redirect "/"
- Will we allow OAuth authentication via a third party?
> maybe in the future.
- What happens if the user with the username or email already exists?
> Gives error message "User Already Exists"
- What happens if the user enters the wrong password confirmation?
> Gives specific error message "Invalid password validation. Please try again"

### Acceptance Criteria
1. Given that I'm a user who has not signed up yet and
> When I'm on the / route
> Then there will be a signup form with an email, username, and password field and a "Sign Up" button to submit the form on the sidebar.

2. When I try to fill out the form with an email or username that already exists with a valid password and press Enter or press the "Sign Up" button
> Then at the top of the form, I will see a red message User with that email or username already exists.

3. When I try to fill out the form with a password shorter than 6 characters and press Enter or press the "Sign Up" button
> Then at the top of the form, I will see a red message Password must be at least 6 characters long.

4. When I try to fill out the form with a valid email, username, and password and press Enter or press the "Sign Up" button
> Then I will be redirected to the homepage at the / route.

5. Given that I am a user that just signed up
> When I refresh the homepage at the / route
> Then I will still be logged in



## Demo User
As a first-time user who wants to demo National Routes, I want to be able to try out the site with a demo user login via a single button click on the login and signup form, so that I can access National Routes without having to go through the trouble of creating a new account.

## Questions
1. What pre-existing data would be available for demo user?
> Custom route, some parks saved into routes and some reviews. 




# Pages

note: It can be assumed that logged-in users also have the same capabilities as the visitor, but not vice-versa.

## Home Page ("/")
* As a visitor: Can search and view existing parks. Displays a form that asks for name, email, password, password confirmation.
* Throws an error if email already exists or password failed confirmation.  
* As a logged-in user: You will gain a profile tab and the ability to save parks to routes (which are displayed on profile). A welcome message is shown.


## Search Results Page ("/search-results")
* Shows a list of results from the search input for parks by Name or State.

## Park Page ('/parks/:id(//+d)')
* As a visitor: Can view park information and read reviews.
* As a logged-in user: Can add a park to routes and set status(Will Visit/Visited), as well as, create/update/delete a review. (<------ BONUS?)

## Profile/Routes Page ('/routes')
* A logged-in user only has access to this feature: Defaults to "Visited" lists. Displays all parks user has chosen from the search with the status of Will Visit/Visited. Contains "Custom Route" option which creates a new route with chosen parks. 

## Notes: 
* What is a shelf going to look like, how are you going to interact with that feature
What buttons will do on each
* have conditional links for whether or not the user is logged



## Questions
### Will the user enter a username or an email address to login?
* User will login via email and password

### What routes should we use for login?
* User will login via /login route

### Where should the user be redirected after login?
* User will be redirected to the / homepage

### Will we allow OAuth authentication via a third party?
* No

### What happens if the user doesn't exist yet?
* Display the message Invalid Login :( please try again.

### What happens if the user enters the wrong password?
* Display the message Invalid Login :( please try again.

### Should this story include allowing a user to reset their password?
* Not yet -- maybe in a future story

### Should logging in use session-based or use token-based authentication?
* We will use session-based auth for now

## Acceptance Criteria
1. Given that I'm a logged-out user and
* When I'm on the /login route
* Then there will be a login form with an email and password field and a "Login" button to submit the form.

2. When I try to fill out the form with an invalid email and password combination and press Enter or press the "Login" button
* Then at the top of the form, I will see a red message Invalid Login :( please try again.

3. When I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button
* Then at the top of the form, I will see a red message Invalid Login :( please try again.

4. When I try to fill out the form with a valid email and password and press Enter or press the "Login" button
* Then I will be redirected to the homepage at the / route.

5. Given that I am a logged-in user
* When I refresh the homepage at the / route
* Then I will still be logged in

6. Given that I am a logged-out user
* When I try to navigate to the homepage at the / route
* Then I will be redirected to the /login route

## Questions
* Will the user enter a username and an email address to signup?
* Will we confirm their password during signup?
* What routes should we use for signup?
* Where should the user be redirected after signup?
* What happens if the user with the username or email already exists?
* What happens if the user enters the wrong password confirmation?

## Acceptance Criteria
1. Given that I'm a user who has not signed up yet and
* When I'm on the /signup route
* Then there will be a signup form with an email, username, and password field and a "Sign Up" button to submit the form.

2. When I try to fill out the form with an email or username that already exists with a valid password and press Enter or press the "Sign Up" button
* Then at the top of the form, I will see a red message User with that email or username already exists.

3. When I try to fill out the form with a password shorter than 6 characters and press Enter or press the "Sign Up" button
* Then at the top of the form, I will see a red message Password must be at least 6 characters long.

4. When I try to fill out the form with a valid email, username, and password and press Enter or press the "Sign Up" button
* Then I will be redirected to the homepage at the / route.
* Given that I am a user that just signed up

5. When I refresh the homepage at the / route
* Then I will still be logged in

# Logout
As a logged-in user, I want to logout via a button on the navigation bar, so that I can hide my account information to the rest of the users on this device.