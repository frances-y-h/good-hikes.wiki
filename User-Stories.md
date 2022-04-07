# Good Hikes User Stories

# Users

* At the top right of the page (inside the nav bar), there should be a div containing:
    - As an unregistered and unauthorized user: a Log In button, and a Register button.
    - As a registered and authorized user: The username displayed, and a Log Out button.

## Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
* So that I can create collections of hikes, and write reviews/comments on hikes. So that I can seamlessly access the site's functionality.

### Acceptance Criteria
* When I'm on the /signup page:
    - I would like to be able to enter my email, username, and preferred password and confirmation password on a clearly laid out form.
    - There should be a form with email, username, password, and confirmed password field.
    - The form should clearly indicate what information is required, and any password requirements.
    - There should be buttons saying "sign up" and "cancel" at the bottom of the form.
    - If the form was submitted with invalid data, the form should re-render with error messages and pre-populated fields excluding password and confirmed password.
    - If I try to register with an email address that is already in use, it notifies me that the email address is already in use, and re-renders the form excluding password and confirmed password.
    - If the form was submitted correctly, I should be redirected to the GoodHikes home page.

## Log In

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
* So that I can access the GoodHikes website, leaving reviews and making personal hike collections. So that I can seamlessly access the site's functionality.

### Acceptance Criteria
* When I'm on the /login page:
    - A form should populate with fields for email and password, with buttons underneath for Log In and "Not a Member? Sign Up"
    - Upon a successful login, I will be redirected to the GoodHikes home page.
    - Upon an unsuccessful login, I would like to see any errors that occurred, and have the form page re-rendered with the email populated.
    - After a successful login, the top nav bar will display our username, showing that we are logged in.
    - After a successful log in, the Log In button should change to a Log Out button, and there should no longer be a Register button.

## Demo

Demo User
* As an unregistered and unauthorized user, I would like an easy to find a clear button on both the /signup and /login pages.
* So that I can access the GoodHikes site as a guest without signing up or logging in.
* So that I can browse hikes registered on the site

Acceptance Criteria:
* When I'm on either the /signup or /login pages:
    - Next to the Register or Sign In button, there is a "Demo User" button allowing me to log in and access the site as a normal user.
    - There should be no credentials required to sign in as a Demo User.
    - Upon clicking the Demo User button, I should be redirected to the home page.
    - When logged in as a Demo user, the Register Button should be gone. The Log Out Button should appear, along with a message stating I am logged in as a demo user.
    - When signed in as a demo user, I should be able to browse hikes, add hikes to a Demo collection, and add reviews to hikes as a Demo user.
    - The demo collections should only be viewable when logged on as the demo user

## Log Out

* As a logged in user, I want to be able log out of of GoodHikes
* So that I can keep my information secure after I am done using GoodHikes.

Acceptance Criteria

* Upon log in, the Log In button in the upper right should be replaced with a Log Out button.
* The button should be visible at the top of the HTML document for every page that I navigate to, for easy access.
* Upon clicking on the log out button:
    - An alert should pop up, notifying me that the website is logging me out.
    - I should be redirected to the home page.
    - After being redirected, the Log Out button should now return to the original state of a Log In button, and my username should no longer show up next to the Log In / Register Buttons.


# Reviews

# Collections

# Search Bar





## Create

### "As a (INSERT ROLE HERE), I want to (INSERT ACTION HERE), so that I can (INSERT REASON HERE)".

### Acceptance Criteria
* 
* 

## Read

### "As a (INSERT ROLE HERE), I want to (INSERT ACTION HERE), so that I can (INSERT REASON HERE)".

### Acceptance Criteria
* 
* 

## Update

### "As a (INSERT ROLE HERE), I want to (INSERT ACTION HERE), so that I can (INSERT REASON HERE)".

### Acceptance Criteria
* 
* 

## Delete

### "As a (INSERT ROLE HERE), I want to (INSERT ACTION HERE), so that I can (INSERT REASON HERE)".

### Acceptance Criteria
* 
* 







## Create

### "As a (INSERT ROLE HERE), I want to (INSERT ACTION HERE), so that I can (INSERT REASON HERE)".

### Acceptance Criteria
* 
* 

## Read

### "As a (INSERT ROLE HERE), I want to (INSERT ACTION HERE), so that I can (INSERT REASON HERE)".

### Acceptance Criteria
* 
* 

## Update

### "As a (INSERT ROLE HERE), I want to (INSERT ACTION HERE), so that I can (INSERT REASON HERE)".

### Acceptance Criteria
* 
* 

## Delete

### "As a (INSERT ROLE HERE), I want to (INSERT ACTION HERE), so that I can (INSERT REASON HERE)".

### Acceptance Criteria
* 
* 