## Sign up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.

    * When I'm on the /signup page:
        * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
        * I would like the website to log me in upon successful completion of the sign-up form.
            * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the sign-up form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
        * So that I can try again without needing to refill forms I entered valid data into.
## Log In
* As a registered user, I want to be able to log in the website via a log-in form.
    * When I am on the /login page:
        * I would like to be able to enter my username and password
        * I would like the website to log me in
    * When I enter invalid data to the log in form:
        * The website should tell me what form field is incorrect
        * The form should maintain the data I had in the form fields (except my password)
## Log Out
* As a logged in user, I want to be able to log out of the website via a log-out button.
    * The log-out button should be on the nav bar on every page except for when you are not a logged in user.
    * When I log out I should be redirected to the homepage

## Questions
* As a logged in user:
    * Should be able: 
        * View questions
        * Ask questions
        * Upvote / Downvote questions
* As a logged out user:
    * Should be able: 
        * View questions

## Answers
* As a logged in user:
    * Should be able:
        * View answers 
        * Answer questions
        * Upvote / Downvote answers
* As a logged out user: 
    * Should be able:
        * View answers

## Comments
* As a logged in user:
    * Should be able: 
        * View comments
        * Add comments to Questions / Answers
        * Upvote / Downvote Comments
* As a logged out user: 
    * Should be able:
        * View comments

## Bonus Search 
* As a logged in user OR logged out user: 
    * Should be able:
        * View search bar
        * Make a search request:
            * The request should redirect me to a new page 
            * The page should have a list of search results ordered by relevancy > upvotes > search order
            * If no results are found, let me know

            