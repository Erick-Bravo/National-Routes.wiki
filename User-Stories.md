
# Login/Header
* As an unauthorized user, I want to be able to login to the website via a form, so that I can access my private information.

### Questions
- Will the user enter a username or an email address to login?
  * User will login via email and password
- What routes should we use for login?
  * User will login via "/login-in" route
- Where should the user be redirected after login?
  * User will be redirected to the "/routes"
- Will we allow OAuth authentication via a third party?
  * Not yet -- maybe in a future story
- What happens if the user doesn't exist yet?
  * Display the message Invalid Login :( please try again.
- What happens if the user enters the wrong password?
  * Display the message Invalid Login :( please try again.
- Should this story include allowing a user to reset their password?
  * Not yet -- maybe in a future story
- Should logging in use session-based or use token-based authentication?
  * We will use token-based auth for now

### Acceptance Criteria
1. Given that I'm a logged-out user and
  * Then there will be a login form with an email and password field and a "Login" button to submit the form in the header.

2. When I try to fill out the form with an invalid email and password combination and press Enter or press the "Login" button
  * Then at the top of the form, I will see a red message Invalid Login :( please try again.

3. When I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button
  * Then at the top of the form, I will see a red message Invalid Login :( please try again.

4. When I try to fill out the form with a valid email and password and press Enter or press the "Login" button
  * Then I will be redirected to the homepage at the / route.

5. Given that I am a logged-in user
  * When I refresh the homepage at the / route
  * Then I will still be logged in


# Signup
As an **unauthorized user**, I want to be able to sign up for the website via a signup form, so that I can access National Routes.

### Questions
- Will the user enter a username and an email address to signup?
  * yes
- Will we confirm their password during signup?
  * yes
- What routes should we use for signup?
  * action="/sign-up"
- Where should the user be redirected after signup?
  * redirect "/"
- Will we allow OAuth authentication via a third party?
  * maybe in the future.
- What happens if the user with the username or email already exists?
  * Gives error message "User Already Exists"
- What happens if the user enters the wrong password confirmation?
  * Gives specific error message "Invalid password validation. Please try again"

### Acceptance Criteria
1. Given that I'm a user who has not signed up yet and
  * When I'm on the / route
  * Then there will be a signup form with an email, username, and password field and a "Sign Up" button to submit the form on the sidebar.

2. When I try to fill out the form with an email or username that already exists with a valid password and press Enter or press the "Sign Up" button
  * Then at the top of the form, I will see a red message User with that email or username already exists.

3. When I try to fill out the form with a password shorter than 6 characters and press Enter or press the "Sign Up" button
  * Then at the top of the form, I will see a red message Password must be at least 6 characters long.

4. When I try to fill out the form with a valid email, username, and password and press Enter or press the "Sign Up" button
  * Then I will be redirected to the homepage at the / route.

5. Given that I am a user that just signed up
  * When I refresh the homepage at the / route
  * Then I will still be logged in

# Demo User
As a first-time user who wants to demo National Routes, I want to be able to try out the site with a demo user login via a single button click on the login and signup form, so that I can access National Routes without having to go through the trouble of creating a new account.

### Questions
1. What pre-existing data would be available for the demo user?
  * Custom route, some parks saved into routes, and some reviews. 

# See all the parks
As a user authorized or not I want to see all parks listed on the homepage.

### Questions
- Does the user need to login to see a list of all parks?
  * No, a list of all parks is available to all users
- How does each park represent?
  * For each park there's a div with an image that represents the park
- What are actions available on parks images?
  * On the click of the icon user would be redirected to /parks/:id(\\d+)
- Is there other ways to see the whole list?
  * On the navbar on every page, there's a link to / homepage

### Acceptance Criteria
1. When going to / homepage
 * Then show the grid of images representing each park
2. When clicking on the image
 * Then redirect to /parks/:id(\\d+), with specific park details

# See details of each park
As a user authorized or not I want to see each park's details.

### Questions
- Are park details available to unauthorized users?
  * Yes
- How can I access park information?
  * Clicking on the park image on the homepage or going to /parks/:id(\\d+) page
- What information is available
  * Park name, location, description, average rating, reviews

### Acceptance Criteria
1. When provided id in /parks/:id(\\d+) is invalid
  * Then show 404 error

##### For logged-out user
2. When logged-out user visit's park's page
  * Then show park name, location, description, average rating, reviews list
  * And show the rate panel
  * And show the Leave Review button
3. When rate panel activated (one of the stars clicked)
  * Then redirect to /sign-in page
4. When the Leave Review button activated
  * Then redirect to /sign-in page

##### For logged-in users
5. When logged-in user visit's park's page
  * Then show park name, location, description, the average rating
  * And show reviews list with user's reviews first and the rest of reviews ordered by date
  * And show rate panel
  * And show drop-down menu with routes to add this park to
  * And show the Leave Review form with textarea and submit button
6. When the park was already visited
  * Then show the Rate panel with propper class setting
7. When the park wasn't yet visited
  * Then to mark park as visited rate the park
  * And the Review form has mandatory rate field

# See all the routes for the user
##### For logged in users only

### Questions
- What route is used?
  * /routes
- What would a new user see?
  * In the list of routes there would be a list Visited and a button to add a new route
  * Visited list is empty
- What would users with many routes see?
  * In the list of routes there would be a list Visited, followed by custom routes and a button to add a new route
  * Visited list as selected.

### Acceptance Criteria

##### As a logged-out user
1. When navigating to "/routes"
  * Then shows 404 page

##### As logged-in user
2. When a new user's created
  * Then routes are listed in the sidebar
  * And only one route listed - Visited
  * And no parks added
  * And the main area has a link "Add parks" that redirects to / homepage
3. When the user has many routes
  * Then routes are listed in the sidebar
  * And Visited route is listed on top and is selected
  * And custom routes are following in alphabetical order
  * And each custom route would have a form with method DELETE and route "/routes/:id(\\d+)"  
4. When parks marked as visited
  * Then parks are listed in the main area
5. When no parks marked as Visited 
  * Then the main area has a link "Add parks" that redirects to / homepage
6. When clicking on the route name
  * Then update the main area with parks assigned in the park

# Create route
##### For logged-in users only

### Questions
- Where can the user access the form to add a new route?
  * /routes 
- Is form visible?
  * No, it's hidden until the Add Route button is not clicked

### Acceptance Criteria
1. When the Add route button clicked
  * Then show hidden form with field "Route name" and "Add route button"
  * And there should be hidden field _csrf on that field
  * And form has method POST and action /routes
2. When the form submitted with an empty field
  * Then show error message "Invalid name :( Try again"
3. When form submitted with route name longer than 150 characters
  * Then show error message "Name is too long :( Try again"
4. When route successfully created
  * Then add park name to the list and select it
  * And the main area has a link "Add parks" that redirects to / homepage


# Add park to the route
##### For logged in users only

### Questions
- How can user add park to the route?
  * On the park page "/parks/:id(\\d+)" through dropdown menu

### Acceptance Criteria
1. When a logged-out user goes to the park page
  * Then the drop-down menu isn't rendered
2. When a logged-in user goes to the park page
  * Then show a drop-down menu with user's routes
  * And allow multiple choice for the form
  * And do not redirect

# Remove park from the route
##### For logged-in users only

### Questions
- How can the user remove the park from the route?
  * On the /routes page select route and press the remove button next to the park
  * On the /parks/:id(\\d+) page through drop-down menu deselect route

### Acceptance Criteria
1. When on /routes page delete the only park in the route list
  * Then remove park from the list and show link "Add parks" that redirects to / homepage in the Main area
2. When on /routes page delete one of many parks in the route list
  * Then update the Main area without removed park
3. When on /parks/:id(\\d+) page 
  * Then deselect route from the drop-down list
  * And do not redirect.

# Rate park/Add park to visited
As a logged in user, I want to be able to rate a park and add it to my visited list, so that I can record where I have been and my experience at the park out of 5 stars.

### Questions
- Where can the user rate the park? 
  
### Acceptance Criteria


# Remove park from visited

### Questions

### Acceptance Criteria


# Add park to the route

### Questions

### Acceptance Criteria


# Remove park from route

### Questions

### Acceptance Criteria


# Add a review on visited parks

### Questions

### Acceptance Criteria


# Remove review

### Questions

### Acceptance Criteria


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



# Logout
As a logged-in user, I want to logout via a button on the navigation bar, so that I can hide my account information from the rest of the users on this device.