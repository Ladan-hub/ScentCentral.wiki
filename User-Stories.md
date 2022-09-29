## Users 

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up via a sign-up form. 
   * When I'm on the `/signup` page:
      * I would like to be able to enter my email, first name, last name, username, and password on a clearly laid out form. 
      * Upon successful submission of the sign-up form, I would like the website to sign me in and direct me to the `/home` page. 
   * When I enter invalid data on the sign-up form:
      * I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries. 

### Log In 

* As a registered and unauthorized user, I want to be able to log in via a log-in form. 
   * When I'm on the `/login` page:
      * I would like to be able to enter my email and password on a clearly laid out form. 
      * Upon successful submission of the log-in form, I would like the website to log me in and direct me to the `/home` page. 
   * I can click on a Demo User button to log me in and allow me access to the website's feature as a normal user. 
   * When I enter invalid data on the sign-up form:
      * I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries.

### Log Out 

* As an authorized user, I want to log out via an easy to find log out button on the navigation bar. 
  * While on any page of the website:
    * I can log out of my account and be redirected to the splash page with the login form visible. 

## Perfume Boutiques 

### Create Boutiques

* As a logged in user, I want to be able to create new boutiques.
  * When I'm on the `/boutiques/new` page:
    * I can enter the name, country, city, address, preview picture URL, and the price range of a new boutique. 

### Viewing Boutiques

* As a logged in user, I want to be able to view a specific boutiques and its associated reviews. 
  * When I'm on the `/boutiques` page:
    * I can view a general list of the boutiques with an image, name, country, city, and price range visible for each boutique. 
  * When I click on a specific boutique, I'd like to be directed to the `/boutiques/:id` page:
    * I can view a specific boutique with its name, country, city, address, pictures, the price range, and the associated reviews. 

### Updating Boutiques 

* As a logged in user, I want to be able to edit my boutique by clicking on an edit button located at the `/boutiques/:id` page. 
  * As I click "Edit" I can have access to a form pre-populated with the previous information. I can make changes to those information.
  * I have access to a "Submit" button. I can make permanent changes to my boutique but clicking that button. 

### Deleting Boutiques 

* As a logged in user, I want to be able to delete my boutique by clicking on a delete button located at the `/boutiques/:id` page. 
  * I can click "Delete" to permanently delete a boutique I have posted. 


## Boutique Reviews 

### Create Reviews 

* As a logged in user, I want to be able to create new reviews.
  * When I'm on the `/boutiques/:id` page:
    * I can write a review on a specific boutique and post it via a "Submit" button. 

 ### Viewing Reviews

* As a logged in user, I want to be able to view the reviews associated with a boutique. 
  * When I'm on the `/boutiques/:id` page:
    * I can view all the reviews written as well as the date they have been posted. 

### Updating Reviews

* As a logged in user, I want to be able to edit my reviews by clicking on an edit button located at the `/boutiques/:id` page right next to 
my review. 
  * As I click "Edit" I can have access to a form pre-populated with the previous information. I can make changes to those information.
  * I have access to a "Submit" button. I can make permanent changes to my review but clicking that button. 

### Deleting Reviews 

* As a logged in user, I want to be able to delete my review by clicking on a delete button located at the `/boutiques/:id` page right next to the "Edit" button on my review. 
  * I can click "Delete" to permanently delete a review I have posted. 


