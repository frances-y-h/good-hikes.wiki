# User Facing Routes

### Nav Bar

Accessible from all pages, displays various links.

-   GET /
-   GET /search?q=:query
-   GET /login (hidden if logged in)
-   GET /signup (hidden if logged in)
-   GET /logout (hidden if not logged in)
-   POST /login (logs in demo user)
-   GET /collections (when logged in, since no profile page)
-   GET /about

## /

### Home Page

Displays a nav bar with title, signup/log in options. Displays a welcome image and message which includes a search bar.
Displays a list of highest rated trails in the data base (top 10).
Displays a footer with fake nav names listing the technologies.

-   NavBar Links
-   GET /hikes/:id
-   GET /search?q=:query

## /login

### Log in page

Displays a log in form

-   NavBar Links
-   POST /login (demo or account holder)
-   GET /signup

## /signup

### Signup page

Displays a signup form

-   NavBar Links
-   POST /signup
-   GET /login

## /hikes/:id

### Hike Profile Page

Displays general information about a specific hike, including an image, name, average rating.
A description and then all the hike database info displayed. The page has a list of all the reviews/ratings associated with hike.

-   NavBar Links
-   GET /hikes/:id/reviews (create review)     || API ROUTE
-   PUT /reviews/:id (to edit review) in place || API ROUTE
-   POST /hikes/:id/reviews (to submit hike)   || API ROUTE
-   DELETE /reviews/:id                        || API ROUTE
-   POST /collections/:id (add to collection)  || API ROUTE

## /collections

### Collections Splash Page

Displays a left hand menu showing all of your collections (including the default collections).
A table of hikes in the center of the page displays the selected collection. By default, the completed hikes collection is shown.

-   NavBar Links
-   GET /collections/:id (updates table display). || API ROUTE
-   POST /collections (add new collection).       || API ROUTE
-   GET /collections/edit (edit name or delete)

## /collections/edit

### Collections Splash Page

Displays a list of collections for that user with edit and delete buttons for each collection.

-   NavBar Links
-   PUT /collections/:id (edit collection)      || API ROUTE
-   DELETE /collections/:id (delete collection) || API ROUTE
-   POST /collections (add new collection)      || API ROUTE

## /search OR /search?q=:query

### Search Page

Displays a search bar with filter toggles and  search results based off user inputted queries

-   NavBar Links
-   GET /hikes/:id
-   POST /search?q=:query (click search button, updates hike table) || API ROUTE
