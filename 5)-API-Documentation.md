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
