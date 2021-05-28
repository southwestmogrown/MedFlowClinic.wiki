# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

##Comments
* A logged-in user may delete one of their own comments, removing it from the list of visible questions without causing a refresh/redirect.

** ```DELETE /medflowclinic/comments/:id```
##Upvotes/Downvotes