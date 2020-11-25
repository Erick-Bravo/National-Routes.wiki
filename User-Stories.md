# Pages

## Home Page
### As a visitor: 
Can search and view existing parks.    
### As a logged-in user: can also search and view existing parks.
                       You will also gain a profile tab and the ability to save parks to routes (which are displayed on profile)
### As a logged-out user: you will see login/sign up options and a welcome screen. 

## Search results page ('/parks')
* can search for books by Title, Author, ISBN and get a list of books matching that cri

## Book pages ('/book')
* as a logged-in user, can set status, ratings, and view, create, and edit reviews 
* as a logged-out user, can see book pages, and read reviews
* will have Title, author, cover picture, description, genre(s), and reviews


## Notes: 
* What is a shelf going to look like, how are you going to interact with that feature
What buttons will do on each
* have conditional links for whether or not user is logged

# Features

## 1. Books
As a logged-in user, I want to be able to view my books' status, reviews, and other info
As a logged-out user, I want to be able to view book pages. 
UI must be accounted for 
When I click My Books, it will display all the books from the database, with their respective ratings and statuses, I should be able to remove books as well. 

## 2. Kindling Shelf 
As a logged-in user, I want to be able to add and view books on my independent shelves from the book page and my profile page.

## 3. Burns (reviews)
* As a logged-in user, I want to be able to see all reviews on a book on that book's page. I want to be able to create reviews and have them persist after, and edit those reviews that I have created. 
* As a logged-out user, I want to be able to see reviews on a book. 


## 4. Torch status
As a logged-in user, I want to be able to set a book to one of three available statuses (torch, torched, will torch)

# Login
As an unauthorized user, I want to be able to login to the website via a form, so that I can access my private information.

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

# Signup
As an unauthorized user, I want to be able to sign up for the website via a signup form, so that I can access Burn Books.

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