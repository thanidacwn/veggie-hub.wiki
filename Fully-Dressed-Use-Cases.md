### Use Case Title: User Registration
Primary Actor: User

* Level: Actor goal
* Precondition: User wants to create a new account to use this application.
* Minimal Guarantees: None
* Success Guarantees: New user account is created.
* Main Success Scenario:
1. User selects the "Sign Up" option.
2. System displays the account registration form.
3. User enters the required information.
4. User submits the registration form.
5. System validates the provided information.
6. If the information is valid, the system creates a new member account and stores the account details.
* Extensions:
6a: If the provided information during registration is incomplete or invalid, the system will prompt the user to correct the information and re-submit the form.

### Use Case Title: User Login
* Primary Actor: User
* Level: Actor goal
* Precondition: User wants to log in to his/her created account.
* Minimal Guarantees: None
* Success Guarantees: User is authenticated and logged in.
* Main Success Scenario:
1. User selects the "Login" option.
2. System displays the login form.
3. User enters his/her registered username and password.
4. User submits the login form.
5. System validates the provided username and password.
6. If the credentials are correct, the system logs the user into their member account.
* Extensions:
6a: If the provided information during authentication is incomplete or invalid, the system will prompt the user to correct the information and re-login.

### Use Case Title: Browsing Restaurants
* Primary Actor: Customer
* Level: Sub-function
* Precondition: Customer wants to browse restaurants in the application and sort them by selected category.
* Minimal Guarantees: Restaurants are shown to the customer.
* Success Guarantees: Restaurants get sorted by customer’s selected category before being shown to said customer.
* Main Success Scenario:
1. Customer, whether logged in or not, accesses the main page of the application.
2. System displays a list of restaurants grouped by default food category and location.
3. Customer selects his/her desired category and location.
4. System filters and displays restaurants based on the selected criteria.
* Extensions: None

### Use Case Title: Viewing Restaurant Information
* Primary Actor: Customer
* Level: Sub-function
* Precondition: Customer wants to see selected restaurant information.
* Minimal Guarantees: None
* Success Guarantees: Customer selected restaurant’s information is shown.
* Main Success Scenario:
1. Customer, whether logged in or not, selects his/her restaurant which he/she is interested in from the browsing page.
2. System displays detailed information about the selected restaurant, including location, menu categories, and reviews.
* Extensions: None

### Use Case Title: Adding a Review
* Primary Actor: Customer
* Level: Actor goal
* Precondition: Customer wants to add their own review to the selected restaurant.
* Minimal Guarantees: None
* Success Guarantees: Customer’s review is added to the database.
* Main Success Scenario:
1. Customer, who is authenticated, decides to add a review for the restaurant from the information page.
2. System displays a review submission form.
3. Customer provides a star rating, review title, and description.
4. Customer submits the review.
5. System stores the review in the database.
* Extensions: 
1a: If the customer is not authenticated, the system will redirect said user to the login page of the application.

### Use Case Title: Managing Reviews
* Primary Actor: Customer
* Level: Actor goal
* Precondition: Customer wants to view all of their past reviews.
* Minimal Guarantees: All of the past reviews of the requested customer is shown.
* Success Guarantees: Customer can choose to remove his/her own review from the customer's own reviews page.
* Main Success Scenario:
1. Customer, who is authenticated, decides to look at his/her past reviews from  the navigation bar.
2. System redirects said customer to his/her own reviews page and shows all of his/her past reviews.
3. Customer chooses to delete any of his/her own reviews within the reviews page.
4. System remove the selected review from the database.
* Extensions: 
2a: If the customer doesn’t have any review yet, there won’t be any to show and the application will tell the customer that there is no review to be shown.
3a: If the customer decides not to delete any of the past reviews, the customer can choose to go back to the main page of this application.
