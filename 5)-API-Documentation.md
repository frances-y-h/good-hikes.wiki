# API-Routes:
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## /hikes/:id

### Hike Profile Page

Displays general information about a specific hike, including an image, name, average rating.
A description and then all the hike database info displayed. The page has a list of all the reviews/ratings associated with hike.

-   GET /hikes/:id/reviews (create review)     
-   PUT /reviews/:id (to edit review) in place 
-   POST /hikes/:id/reviews (to submit hike)   
-   DELETE /reviews/:id                       
-   POST /collections/:id (add to collection) 

## /collections

### Collections Splash Page

Displays a left hand menu showing all of your collections (including the default collections).
A table of hikes in the center of the page displays the selected collection. By default, the completed hikes collection is shown.

-   GET /collections/:id (updates table display).
-   POST /collections (add new collection).      


## /collections/edit

### Collections Splash Page

Displays a list of collections for that user with edit and delete buttons for each collection.

-   PUT /collections/:id (edit collection)     
-   DELETE /collections/:id (delete collection)
-   POST /collections (add new collection)      

## /search OR /search?q=:query

### Search Page

Displays a search bar with filter toggles and  search results based off user inputted queries

-   POST /search?q=:query (click search button, updates hike table) 
