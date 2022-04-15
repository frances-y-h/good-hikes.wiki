# Good Hikes User Stories

# 1) Required: Authentication & Setup

### Replace default README File

-   As a Project Manager, I want to see a completed Readme file...
    -   so that I can understand more about your project.
-   Acceptance Criteria:
    -   [ ] Readme located at the root of your project has been updated with info from the wiki.

### Replace default favicon File

-   As a Project Manager, I want to see an updated favicon...
    -   so that I can easily identify your application in a list of tabs.
-   Acceptance Criteria:
    -   [ ] Favicon has been updated from the default icon provided by the project starter.
    -   https://favicon.io/emoji-favicons/national-park/

### Added: Navigation Bar 

-   As a User, I want to see a navigation bar at the top of the page
    -   so that I can easily navigate around the website.

-   Acceptance Criteria:
    -   [ ] At the top right of the page (inside the nav bar), there should be a div containing a search bar and link to the home page:
        -   [ ] As an unregistered and unauthorized user: a Log In button, a signup button and a demo button.
        -   [ ] As a registered and authorized user: The username displayed, and a Log Out button.
        -   [ ] When on the search page, the search bar moves to the body of the page.


### Deploy for the first time

-   As a Developer, I want to deploy my starter app to Heroku...
    -   so that I can make sure I can deploy changes consistently.
-   Acceptance Criteria:
    -   [ ] The cloned starter app has been deployed to Heroku.

### Create Link for About Page on the Home Page

-   As a Developer, I want to display links to my GitHub and LinkedIn profiles...
    -   so that prospective hiring managers can learn more about me after looking at my project.
-   Acceptance Criteria:
    -   [ ] There's a link to an about page containing all creators LinkedIn and GitHub profiles on the homepage of the application.

### Sign Up Functionality

-   As a User, I want to create an account...
    -   So I can seamlessly access the site's functionality.
    -   Added: So that I can create collections of hikes, write reviews/comments on hikes. 

-   Acceptance Criteria:
    -   [ ] A link/button appears in the navigation for Sign Up (only when not already logged in)
    -   [ ] When clicking the link/button the user is redirected to a sign up form.
        -   [ ] Added: The form contains clear labeled fields: username, email, password, and confirm password
        -   [ ] Added: The form has a "Sign Up" button"
        -   [ ] Added: There is also a "Cancel" button that redirects the user to the homepage when clicked
    -   [ ] After filling out the form and clicking a Submit button an account is created.
    -   [ ] The user is redirected to the home page after a successful account creation.
    -   [ ] The username will display if the logged in user in the upper right hand corner of the navbar.
    -   [ ] Added: If the form was submitted with invalid data, the form should re-render with error messages and pre-populated fields excluding password and confirmed password.
        -   [ ] Added:  If I try to register with an email address or username that is already in use, it notifies me that the email address or username is already in use, and re-renders the form excluding password and confirmed password.


### Login Functionality

-   As a [pre-register] User, I want to login with my previously created account ..
    -   So that I can seamlessly access the site's functionality.
    -   Added: So that I can create collections of hikes, write reviews/comments on hikes. 
-   Acceptance Criteria:
    -   [ ] A link/button appears in the navigation for Log In (only when not already logged in)
    -   [ ] When clicking the link/button the user is redirected to a login form [on a new page].
        -   [ ] Added: The form contains clearly labeled fields: email address, password
        -   [ ] Added: The form contains clear labeled fields: email address, password
        -   [ ] Added: The form has a "Log In" button
        -   [ ] Added: The form has a "Cancel" button that sends the user to the home page without logging in.
        -   [ ] Added: The form has a "Don't have an account? Sign Up" link.
    -   [ ] After filling out the form with username and password and clicking a Login button the user is logged in.
    -   [ ] The user is redirected to the homepage after logging in.
    -   [ ] The user can visually identify they’ve been logged in by having their username displayed in the navigation bar.
        -   [ ] Added: The signup and log-in buttons will no longer be visible and a logout button appears
    -   [ ] Added: If the form was submitted with invalid data, the form should re-render with error messages and pre-populated email.
    

### LogIn/Signup Error handling Complete

-   As a Developer, I want to validate the LogIn/Signup forms being submitted...
    -   so my users have a good experience when using my application.
-   Acceptance Criteria:
    -   [ ] (Log In) If the username/password combination is wrong, or the user does not exist the login fails.
    -   [ ] (Log In) A message is displayed that the login failed for the provided email address and password.
    -   [ ] (Sign Up) If the username/email already exists, the signup form fails.
    -   [ ] (Sign Up) A message is displayed to the end user indicating which fields are invalid.

### Logout Functionality Complete

-   As a Logged in User, I can log out of my account...
    -   so I can ensure it isn’t used without my permission.
    -   Added: so I can keep my information secure after i am finished using the website 

-   Acceptance Criteria:
    -   [ ] A link/button appears in the navigation for Log Out (only when logged in)
        -   [ ] Added: The navbar is correctly displayed on all page views of the website 
    -   [ ] When clicking this button/link the session ends and the user is logged out.
        -   [ ] Added:  An alert should pop up, notifying me that the website is logging me out.
        -   [ ] Added:  After logging out, the user should be redirected to the home page.
        -   [ ] Added:  After being redirected, the navbar should now show a Log In/Sign Up button, and no logout button or username should remain in the navbar.
    -   [ ] After logging out, when traveling to other pages in the app the user does not appear to be logged in.
    -   [ ] The logged out user can log in with a separate account without issue.

### Demo Login Functionality Complete

-   As a Project Manager [or New User], I can use a Demo Account...
    -   so that I can use the application without having to use the signup form [or logging in].

-   Acceptance Criteria:
    -   [ ] A link/button appears in the nav bar titled “Demo Login” (only when logged out).
    -   [ ] When clicking this button/link the user is automatically logged in as a Demo User (a previously created account for testing) without the need to fill out the signup/login form.
    -   [ ] The user is redirected as if they successfully completed the Log In form.
    -   [ ] Added: When logged in as a Demo user, the signup and login buttons should be replaced with the username and a logout button
    -   [ ] Added: As a demo user, I should have access to the same functionality and views as any other user logged into the site
        -   [ ] Added: Specifically, I should have access to seeded demo collections and be able to edit seeded demo reviews

### Auth Styling Complete

-   As a User, I would like to see at least basic styling on the signup and login forms...
    -   so that the application doesn’t appear too similarly to the default application provided.
    -   NOTE: Specific style choices are up to you. But use common sense given your time, ability and wireframes.
-   Acceptance Criteria:
    -   [ ] Sign up and Login forms have been styled appropriately.



# 2) Reviews

## Read Reviews

-   As a user (logged in or logged out) on a hike page I can see all of the reviews (both verbal content and a rating) for a specific hike...

    -   so I can make informed decision whether I want to take a specific hike

-   Acceptance Criteria:
    -   On a specific hike's profile page, under the hike's main descriptive information:
        -   [ ] There is a visual and numerical representation of the average rating for the hike
        -   [ ] Under that, there is a list of reviews, if any exist
        -   [ ] Each review consists of an individual user's rating (1-5) and optional comment text and the date hiked.
        -   [ ] The reviews are listed in order from most recently created.
        -   [ ] The list of reviews, if any, should be easy to read and tell apart from one another, listing a maximum of ten reviews per page.

## Create Reviews

-   As a logged in user I can evaluate a chosen hike using rating and I can leave a review for this hike...
    -   so that I can contribute to the site and share my hike knowledge with other users
-   As a logged in user I can rate the hike with only numerical rating without leaving a text review...

    -   because sometimes I'm exhausted after a good hike so I can't type a lot

-   Acceptance Criteria:
    -   [ ] On a specific hike page, there should be a button located before all Reviews that says 'Write a Review'
    -   [ ] When I click this button, a form pops up for creating a new review.
    -   [ ] In the form:
        -   [ ] There should be a star selector to assign the users rating for that trail. The user must select a rating of 1-5.
        -   [ ] There should be a textarea field for optional comment to append to the review.
        -   [ ] There should be a "Cancel" button to close out the Write Review form.
        -   [ ] The user should be able to click outside of the form to close the form, without submitting any inputted data.
        -   [ ] The form should clearly indicate what information is necessary.
        -   [ ] If the form is submitted with invalid data, the form should be rendered again with any error messages displayed and fields pre-populated with any data that was submitted.
        -   [ ] If the form is submitted with valid data, the form disappears, and the hike page now shows the user's rating/review added, without refreshing the page.

## Update Reviews

-   As a logged in user, I can edit my reviews I made...

    -   so that I can make changes to my reviews as desired

-   Acceptance Criteria:
    -   [ ] There should be a button under all reviews I created to edit that review
    -   [ ] Reviews created by different users do not show an edit button.
    -   [ ] When clicked, the edit button should reveal a pop-up form pre-populated with review info with a "Cancel" and "Submit" button
    -   [ ] The user should be able to click outside of the form to close the form, without submitting any inputted data.
    -   [ ] Upon submission, if invalid data is submitted, errors should be displayed for user.
    -   [ ] Upon submission, if valid data is submitted, form should close and review should be updated with new data without reloading the page.

## Delete Reviews

-   As a logged in user, I can delete my own ratings/reviews...

    -   so that I can remove my own content if I decide I'd like to

-   Acceptance Criteria:

    -   [ ] Each review should have a delete button at the bottom of the review, if they created the review.
    -   [ ] Reviews created by different users do not show a delete button.
    -   [ ] After clicking delete, a pop-up form with "Cancel" and "Delete" buttons.
    -   [ ] After clicking the "Cancel" button, or outside of the pop-up form, the form closes, and the review is still in place.
    -   [ ] After clicking the "Delete" button, the form closes, and the review deleted from the page without refreshing.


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
        My custom hikes (0)
        [Button] to add collections
        ```
    -   [ ] On the center of the screen, it shows my completed hikes collection.
    -   [ ] When the user clicks on a collection name on the left menu, it will take them to that collection's page.
    -   [ ] I can save the same hike in multiple collections.

## Create Collections

-   Acceptance Criteria:
    -   [ ] When I click on the "Add Collection" button, a small div saying "Add a collection [input field] [Add button]" shows up without needing to refresh the page.
    -   [ ] I can type in less than 255 characters for the collection name.
    -   [ ] After I successfully created a collection, the "My collections" updates without needing to refresh page.
    -   [ ] If I submit a duplicate name, a message displays under the input field saying "Collection name already exists."

## Update Collections

-   Acceptance Criteria:
    -   [ ] There will be an edit link for all collections inside the My Hikes (Collection View) page in the left menu.
    -   [ ] After I clicked on the "Edit" link, I'll been taken to a page showing all my collections.
    -   [ ] On the Edit Collections page, there will be a delete button and "Rename" button.
    -   [ ] If I click on the "Rename" button, there is an input field pre-populated with the collection name. "Rename" Button is changed to "Update", and a "Cancel" button appears. The delete button is still there.
    -   [ ] If I enter an empty string, a string longer than 255 characters, or a duplicate name I get an alert message.
    -   [ ] After I pressed the "Update" button, the collection name is updated without needing to refresh page. The "Update" and "Cancel" buttons are replaced with the "Rename" button again.

## Delete Collections

-   Acceptance Criteria:
    -   [ ] when I am in the "Edit Collections" page, I can click the delete button to the right of the collection I want to delete.
    -   [ ] Upon clicking the delete button, a pop-up will let the user know how many hikes are in that collection.
    -   [ ] There will be a "Delete" and "Cancel" button.
    -   [ ] Upon clicking outside the pop-up form, or clicking the "Cancel" button, the form will close, and the hike will not be deleted.
    -   [ ] Upon clicking the "Delete" button, the form will close, and the collection is deleted without refreshing the page.
    -   [ ] Updated list of remaining collections is displayed to the user.

## CRUD for hikes in collections

## Add a Hike to a Collection

-   Acceptance Criteria:
    -   [ ] As a logged out user, when on a specific hike's page, there is a "Login" button to redirect the user to the Login page.
    -   [ ] As a logged in user, when on a specific hike's page, there is a yellow drop-down on the right side of the screen to add this hike to one of my collections.
    -   [ ] The drop-down menu has a responsive button, if the hike is not in the "Want to Hike" collection, this button will add the current hike to the "Want To Hike" collection, and a check mark will appear inside the button, alerting the user of the update and will have a message underneath the button.
    -   [ ] The drop-down menu has a responsive button, if the hike is in the "Want to Hike" collection, this button will remove the current hike from the "Want To Hike" collection, and the check mark will disappear inside the button alerting the user of the update, and will have a message underneath the button.
    -   [ ] The drop-down menu has an arrow button to open a form listing all of that users's collections.
    -   [ ] The drop-down list has check marks next to each collection that contain the current hike.
    -   [ ] The drop-down list has a field to add a new collection for that user. Clicking "Add" will add the collection to the list, but not automatically save the current hike in the newly added collection. This form will not allow empty, duplicate, or strings longer than 255 characters for inputs, if these are entered, the user will be notified that an error has occurred above the input field.
    -   [ ] The drop-down list has "Update Collection(s)" button. Upon clicking this button, the collections are updated according the check marks in the drop-down list.
    -   [ ] After a successful update, a message will display "Collection Updated!"
    -   [ ] The drop-down list will close if the user clicks outside of the list.
    -   [ ] If there are any issues, an error message will display underneath the drop-down button.

## Update Hikes in Collection

-   Acceptance Criteria:
    -   [ ] To update the hikes in collections, I need to go to "My Hikes" page, go to the specific collection page, so you can see the hikes listed under.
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
