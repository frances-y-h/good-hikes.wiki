# API-Routes:
`This web app` uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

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

-   GET /collections/:id (updates table display). || API ROUTE
-   POST /collections (add new collection).       || API ROUTE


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

-   POST /search?q=:query (click search button, updates hike table) || API ROUTE
