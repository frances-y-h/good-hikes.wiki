# Good Hikes User Stories

# 0) Required User Stories: Authentication & Setup

### Replace default README File

-   As a Project Manager, I want to see a completed Readme file...
    -   so that I can understand more about your project.
-   Acceptance Criteria:
    -   [ ] Readme located at the root of your project has been updated with info from the wiki.
    -   See https://github.com/adamLovettApps/JamOut/blob/main/README.md for an example.

### Replace default favicon File

-   As a Project Manager, I want to see an updated favicon...
    -   so that I can easily identify your application in a list of tabs.
-   Acceptance Criteria:
    -   [ ] Favicon has been updated from the default icon provided by the project starter.
    -   See https://www.favicon-generator.org/ for a simple favicon generator
    -   https://favicon.io/emoji-favicons/national-park/

### Deploy for the first time

-   As a Developer, I want to deploy my starter app to Heroku...
    -   so that I can make sure I can deploy changes consistently.
-   Acceptance Criteria:
    -   [ ] The cloned starter app has been deployed to Heroku.

### Create About Links on the Home Page

-   As a Developer, I want to display links to my GitHub and LinkedIn profiles...
    -   so that prospective hiring managers can learn more about me after looking at my project.
-   Acceptance Criteria:
    -   [ ] Links to your LinkedIn and GitHub profiles should appear on the homepage of your application

### Sign Up Functionality

-   As a User, I want to create an account...
    -   so I can use the website.
-   Acceptance Criteria:
    -   [ ] A link/button appears in the navigation for Sign Up (only when not already logged in)
    -   [ ] When clicking the link/button the user is redirected to a sign up form.
    -   [ ] After filling out the form and clicking a Submit button an account is created.
    -   [ ] A message is displayed to the user indicating that the account has been created. (optional)
    -   [ ] The user is redirected to an appropriate page (determined by the developer)
    -   [ ] The user has some indication that the user is now logged in.

### Login Functionality

-   As a User, I want to login with my previously created account ..
    -   so I can use the website.
-   Acceptance Criteria:
    -   [ ] A link/button appears in the navigation for Log In (only when not already logged in)
    -   [ ] When clicking the link/button the user is redirected to a login form.
    -   [ ] After filling out the form with username and password and clicking a Login button the user is logged in.
    -   [ ] A message is displayed to the user indicating that the user has successfully logged in (optional)
    -   [ ] The user is redirected to an appropriate page (determined by the developer)
    -   [ ] The user can visually identify they’ve been logged in by having their username displayed in the navigation bar.

### LogIn/Signup Error handling Complete

-   As a Developer, I want to validate the LogIn/Signup forms being submitted...
    -   so my users have a good experience when using my application.
-   Acceptance Criteria:
    -   [ ] (Log In) If the username/password combination is wrong, or the user does not exist the login fails.
    -   [ ] (Log In) A message is displayed to the end user indicating which fields are invalid.
    -   [ ] (Sign Up) If the username/email already exists, the signup form fails
    -   [ ] (Sign Up) A message is displayed to the end user indicating which fields are invalid.

### Logout Functionality Complete

-   As a Logged In User, I can log out of my account...
    -   so I can ensure it isn’t used without my permission.
-   Acceptance Criteria:
    -   [ ] A link/button appears in the navigation for Log Out (only when logged in)
    -   [ ] When clicking this button/link the session ends and the user is logged out.
    -   [ ] When refreshing the page or traveling to other pages the user does not appear to be logged in
    -   [ ] The logged out user can log in with a separate account without issue.

### Demo Login Functionality Complete

-   As a Project Manager, I can use a Demo Account...
    -so that I can use the application without having to use the signup form.
-   Acceptance Criteria:
    -   [ ] A link/button appears in the navigation form and/or Login Form titled “Demo Login” (only when logged out)
    -   [ ] When clicking this button/link the user is automatically logged in as a Demo User (a previously created account for testing) without the need to fill out the signup/login form.
    -   [ ] The user is redirected as if they successfully completed the Log In form.

### Auth Styling Complete

-   As a User, I would like to see at least basic styling on the signup and login forms...
    -   so that the application doesn’t appear too similarly to the default application provided.
    -   NOTE: Specific style choices are up to you. But use common sense given your time, ability and wireframes.
-   Acceptance Criteria:
    -   [ ] Sign up and Login forms have been styled appropriately.

# 1) Users

-   At the top right of the page (inside the nav bar), there should be a div containing:
    -   As an unregistered and unauthorized user: a Log In button, and a Register button.
    -   As a registered and authorized user: The username displayed, and a Log Out button.

## Sign Up

-   As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form...

    -   So that I can create collections of hikes, and write reviews/comments on hikes. So that I can seamlessly access the site's functionality.

-   Acceptance Criteria:
    -   When I'm on the /signup page:
        -   [ ] I would like to be able to enter my email, username, and preferred password and confirmation password on a clearly laid out form.
        -   [ ] There should be a form with email, username, password, and confirmed password field.
        -   [ ] The form should clearly indicate what information is required, and any password requirements.
        -   [ ] There should be buttons saying "sign up" and "cancel" at the bottom of the form.
        -   [ ] If the form was submitted with invalid data, the form should re-render with error messages and pre-populated fields excluding password and confirmed password.
        -   [ ] If I try to register with an email address that is already in use, it notifies me that the email address is already in use, and re-renders the form excluding password and confirmed password.
        -   [ ] If the form was submitted correctly, I should be redirected to the GoodHikes home page.

## Log In

-   As a registered and unauthorized user, I want to be able to log in to the website via a log-in form...

    -   So that I can access the GoodHikes website, leaving reviews and making personal hike collections. So that I can seamlessly access the site's functionality.

-   Acceptance Criteria:
    -   When I'm on the /login page:
        -   [ ] A form should populate with fields for email and password, with buttons underneath for Log In and "Not a Member? Sign Up"
        -   [ ] Upon a successful login, I will be redirected to the GoodHikes home page.
        -   [ ] Upon an unsuccessful login, I would like to see any errors that occurred, and have the form page re-rendered with the email populated.
        -   [ ] After a successful login, the top nav bar will display our username, showing that we are logged in.
        -   [ ] After a successful log in, the Log In button should change to a Log Out button, and there should no longer be a Register button.

## Demo User

-   As an unregistered and unauthorized user, I would like an easy to find a clear button on both the /signup and /login pages...

    -   So that I can access the GoodHikes site as a guest without signing up or logging in.
    -   So that I can browse hikes registered on the site

-   Acceptance Criteria:

    -   When I'm on either the /signup or /login pages:
        -   [ ] Next to the Register or Sign In button, there is a "Demo User" button allowing me to log in and access the site as a normal user.
        -   [ ] There should be no credentials required to sign in as a Demo User.
        -   [ ] Upon clicking the Demo User button, I should be redirected to the home page.
        -   [ ] When logged in as a Demo user, the Register Button should be gone. The Log Out Button should appear, along with a message stating I am logged in as a demo user.
        -   [ ] When signed in as a demo user, I should be able to browse hikes, add hikes to a Demo collection, and add reviews to hikes as a Demo user.
        -   [ ] The demo collections should only be viewable when logged on as the demo user

## Log Out

-   As a logged in user, I want to be able log out of of GoodHikes...

    -   So that I can keep my information secure after I am done using GoodHikes.

-   Acceptance Criteria:

    -   [ ] Upon log in, the Log In button in the upper right should be replaced with a Log Out button.
    -   [ ] The button should be visible at the top of the HTML document for every page that I navigate to, for easy access.
    -   [ ] Upon clicking on the log out button:
        -   [ ] An alert should pop up, notifying me that the website is logging me out.
        -   [ ] I should be redirected to the home page.
        -   [ ] After being redirected, the Log Out button should now return to the original state of a Log In button, and my username should no longer show up next to the Log In / Register Buttons.

# 2) Reviews

## Read Reviews

-   As a user (logged in or logged out) on a hike page I can see all of the reviews (both verbal content and a rating) for a specific hike...

    -   so I can make informed decision whether I want to take a specific hike

-   Acceptance Criteria:
    -   On a specific hike's profile page, under the hike's main descriptive information:
        -   [ ] There is a visual and numerical representation of the average rating for the hike
        -   [ ] Under that, there is a list of reviews, if any exist
        -   [ ] Each review consists of a individual user's rating (1-5) and some optional text
        -   [ ] The reviews are listed in order from most recently updated or created
        -   [ ] The list of reviews, if any, should be easy to read and tell apart from one another (10? reviews per page)

## Create Reviews

-   As a logged in user I can evaluate a chosen hike using rating and I can leave a review for this hike...
    -   so that I can contribute to the site and share my hike knowledge with other users
-   As a logged in user I can rate the hike with only numerical rating without leaving a text review...

    -   because sometimes I'm exhausted after a good hike so I can't type a lot

-   Acceptance Criteria:
    -   [ ] On a specific hike page, there should be a button located before all Reviews that says 'Add a review'
    -   [ ] When I click this button, it takes me to a form or a form pops up (???) for creating a new rating/review
    -   [ ] In the form:
        -   [ ] There should be a field for a numerical rating of trail (1-5)
        -   [ ] There should be a textarea field for a text review
        -   [ ] If pop-up form there should be a small button for closing the form
        -   [ ] The form should clearly indicate what information is necessary
        -   [ ] If the form is submitted with invalid data, the form should be rendered again with any error messages displayed and fields pre-populated with any data that was submitted
        -   [ ] If the form is submitted with valid data, I should be redirected to the hike page with my rating/review added
        -   [ ] Or the modal/pop-up should disappear and the review should appear at the top of the list

## Update Reviews

-   As a logged in user, I can edit my reviews I made...

    -   so that I can make changes to my reviews as desired

-   Acceptance Criteria:
    -   [ ] There should be a button under all reviews I created to edit that review
    -   [ ] when clicked, the edit button should reveal a form(pop-up) pre-populated with rating/review info and a submit button
    -   [ ] If pop-up form there should be a small button for closing the form
    -   [ ] Form should contain valid data, if not errors should be displayed for user
    -   [ ] Fetch new post data on successful submission
    -   [ ] If submitted without error, form should close/hide and rating/review should be updated with new data

## Delete Reviews

-   As a logged in user, I can delete my own ratings/reviews...

    -   so that I can remove my own content if I decide I'd like to

-   Acceptance Criteria:

    -   [ ] Each rating/review should have a delete button if I created the rating/review
    -   [ ] Perform a check to ensure the user is deleting their own rating/review
    -   [ ] After clicking delete, prompt user to confirm or cancel
    -   [ ] Upon successful submission of request, remove rating/review from page (without refreshing)

# 3) Collections

## Get Collections

-   As a registered user, I want to be able to access my collections when I go to "My Hikes" page...

    -   so ...

-   Acceptance Criteria:
    -   [ ] on the "My Hikes" page, the left side bar shows my collections, starting from the default:
        ```
        Collections [Edit]
        All (5)
        Want to hike (0)
        Planneed hikes (upcoming hikes) (0)
        Hiked (0)
        ----
        My Collections
        My custom hikes (0)
        [Button] to add collections
        ```
    -   [ ] on the center of the screen, it shows my recently added/edit hikes, also pointing out which collections they are in
    -   [ ] clicking on the collections, it will take me to a page with hikes saved under the collections. I can save the same hike in multiple Collection.

## Create Collections

-   Acceptance Criteria:
    -   [ ] When I click on the button to add collection, a small div saying "Add a collection [input field] [Add]" shows up without needing to refresh the page.
    -   [ ] I can type in less than 50 characters for the collection name.
    -   [ ] after I successfully created a collection, the "My collections" updates without needing to refresh page.
    -   [ ] if I accidentally typed in a duplicate name, an alert pops up and says "Collection could not be created. Collection name is either invalid or duplicate".

## Update Collections

-   Acceptance Criteria:
    -   [ ] in order to updated the name of my collections, there is a button next to "Collections"
    -   [ ] After I clicked on the button "Edit", I'll been taken to a page showing all my customer collection names, with [Edit][delete] button
    -   [ ] If I click on the [Edit] button, the field becomes an input field pre-populated with the information. [Edit] Button is changed to [Update], and [cancel] showed up. [Delete] button is still there.
    -   [ ] After I pressed the [update] button, the information updated without needing to refresh page.
    -   [ ] If I enter empty string/ duplicate/ or more than 50 characters, I get an alert message.

## Delete Collections

-   Acceptance Criteria:
    -   [ ] when I am in the "Edit my collections" page, I can click the [delete] button right next to the name of the collection I want to delete.
    -   [ ] If there are hikes saved under the collection, I will get an alert message making sure I want to delete it.
    -   [ ] after clicking [delete], the collection is going without refreshing the page.

## CRUD for hikes in collections

-   after I go into any of my collections page, I can see the list of hikes I've added to the collection.

## Add a Hike

-   Acceptance Criteria:
    -   [ ] to Add a hike to any of the collections, I have to be at the Hike page. If I am logged in, I can see "Want to Hike". It is a dropdown menu with multiple check boxes of list of collections, both default and custom, that I can add to.
    -   [ ] After clicking on the collection I want to add to and click [Add], a small line of word saying "added to xxx collection" appeared under the dropdown menu.

## Update Hikes in Collection

-   Acceptance Criteria:
    -   [ ] to update the hikes in collections, I need to go to "My Hikes" page, go to the specific collection page, so you can see the hikes listed under.
    -   [ ] In the table hikes, there is a column named "Collections", and with a [edit] button
    -   [ ] If I click on that button, an dropdown menu that is similar to the Add dropdown menu appeared.
    -   [ ] It is a dropdown menu with multiple check box, I check and uncheck the ones I desired, and click the [update] button on the bottom of menu.
    -   [ ] Hikes table will update without refresh.

## Delete a Hike

-   Acceptance Criteria:
    -   [ ] When I am looking at the hikes table, there is an [X] button (or [delete] button) at the end of the row.
    -   [ ] If I click on the delete button, the hike will disappear from the table without refresh.

# 4) Search

## Search Bar on Home page (Whether Signed in or Not)

-   As a User, I want to be able to type a query in a search bar and see relevant hike results in a dropdown pop up.
    -   So that I can find hikes relevant to my interests or needs
-   As a User, when I type in a hike name, a location, or a tag, I expect to see a list of relevant hike results in a dropdown pop up
    -   So that I can find relevant hikes via different search criteria
-   As a User, when I click on a hike result I expect to be taken to that hike's details page
    -   So that I can view more details about the hike of interest
-   As a User, when I want to do a more advanced search, I expect to find a link at the bottom of the results list that takes me to a search page with advanced search options
    -   So that I can better find what I am looking for
-   As a User, when my query returns no results, I expect to find a message that let's me know no results were found and a link to a more advanced search page

    -   So that I can better find what I am looking for

-   Acceptance Criteria:

    -   [ ] When I'm on the home page (/) there should be a search bar in the nav bar
    -   [ ] The search bar should have greyed out placeholder text with instructions that read "Search Hikes"
    -   When I type in a search query:
        -   [ ] and results are found, a list of relevant results appear below the search bar
            -   [ ] At the bottom of the list of relevant results I expect to see a link that reads "See all results for <"search query">
                -   [ ] When I click this link I expect to be taken to another page that shows advanced search options
        -   [ ] and no results are found, a message appears letting me know there are "No matches found"
            -   [ ] Below that message is a link that reads "Continue your search for '{query}..."
                -   [ ] When I click this link I expect to be taken to another page that shows advanced search options

## Advanced Search Page (Whether Signed in or Not)

-   As a User, when i want to refine my search, i expect to find a search page with advanced search options, including filters to help narrow my search

    -   so that i can find the most relevant hikes to fit my needs

-   Acceptance Criteria:
    -   [ ] Upon being redirected to this page, I expect to find a title: "Search" above a search bar, with a "search" button next to it
    -   [ ] The search bar should be prepopulated with my initial search query from the home page
    -   [ ] I expect to see various dropdown menus that let me toggle whether to include various types of hikes
    -   [ ] There should be a menu for state, city, tags, and bonus (hike properties such as length, elevation change, etc)
    -   [ ] Below the search bar and toggle menus, i expect to see a list of Hikes pre-populated based on my original search query
    -   [ ] After updating my search query and clicking the search button, I expect the list of hikes to re-populate based on my updated search query
    -   [ ] When i click on a specific hike, I expect to be redirected to a profile page for that hike

## TEMPLATE

### Create

### Read

### Update

### Delete

-   "As a (INSERT ROLE HERE), I want to (INSERT ACTION HERE)...
    -   so that I can (INSERT REASON HERE)".
-   Acceptance Criteria:
    -   [] check item one
