* User-facing routes

## ```/login```

## Log in page
This page displays a login form

* GET ```/login```
* POST ```/login```

## ```/signup```
## Sign-up page

This page displays a signup form.

## Sign up page
* ```GET /signup```
* ```POST /signup```

## ```/```

## Frontpage
If the user is not logged in, the page will show the 5 most recent questions asked. There will be a navigation bar that displays the "Log in" and "Sign Up" buttons. 

If a regular user is logged in, the page will display their 5 most recently asked questions. The vote score of each question will be displayed. Displays the user name and "Ask Question" button.

If a professional user is logged in, the page will display their 5 most recently asked and 5 most recently answered questions. The vote score of each question and answer will be displayed.
This page will always display an "Ask Question" button.

* ```GET /```
* ```POST /questions```

## ```/questions/:id```

* ```GET /questions/:id```
* ```POST /questions/:id/votecount```

## ```/answers/:id```


