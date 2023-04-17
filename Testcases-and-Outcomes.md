# Feature: Database (Req 1) 
1. Test case: Shoe Database Functionality
> * Preconditions: The shoe database should exist.
> * Input: The user will add a new shoe with tags, name, price, and description.
> * Expected output: Verify that the new shoe has been successfully added to the shoe database and that it can be retrieved with all its information. 
> * Outcome: Shoe is verified when added successfully to the database.
2. Test case: User Database Functionality
> * Preconditions: The user database should exist.
> * Input: This user will add a new user with userID, name, email, and password.
> * Expected output: Verify that the new user has been successfully added to the user database and that it can be retrieved with all its information.
> * Outcome: User is verified when added successfully to the database.
3. Test case: Financial Database Functionality
> * Preconditions: The financial database should exist. The user should have a valid payment method associated with their account.
> * Input: The user will complete a transaction by buying a shoe and making a payment.
> * Expected output: Verify that the financial information of the transaction has been successfully added to the financial database, and that the payment has been received and distributed correctly.
> * Outcome: Transaction is verified when successfully added to the database.
4. Test case: Shoe Database is Updated
> * Preconditions: The shoe database should exist, and it should have at least one shoe already added.
> * Input: The user will modify the details of an existing shoe in the shoe database.
> * Expected output: Verify that the updated details of the shoe have been successfully saved in the shoe database, and that they can be retrieved with the new information.
> * Outcome: Shoe details verified when successfully added to the database. 
5. Test case: User Database is Updated
> * Preconditions: The user database should exist, and it should have at least one user already added.
> * Input: The user will update the email address of an existing user in the user database.
> * Expected output: Verify that the updated email address of the user has been successfully saved in the user database, and that it can be retrieved with the new information.
> * Outcome: User email is verified when successfully added in the database.

# OPTED OUT Feature: Search (Req 2) 

_1. Test case: Search by keyword_
_> * Preconditions: The shoe database should exist, and it should have at least one shoe already added._
_> * Input: User enters "Nike Air" in the search bar_
_> * Expected output: The search results display all shoes that have "Nike Air" in their name or description._
_> * Outcome: Not Implemented yet
_2. Test case: Filter by price range_
_> * Preconditions: The shoe database should exist, and it should have at least one shoe already added._
_> * Input: User selects a price range "low to high" or of 00-50_
_> * Expected output: The search results display all shoes that fall within that price range or ascends._
_> * Outcome: Not Implemented yet
_3. Test case: Filter by shoe size_
_> * Preconditions: The shoe database should exist, and it should have at least one shoe already added._
_> * Input: User selects a shoe size of 9.5_
_> * Expected output: The search results display all shoes that are available in size 9.5._
_> * Outcome: Not Implemented yet
_4. Test case: Filter by shoe brand _
_> * Preconditions: The shoe database should exist, and it should have at least one shoe already added._
_> * Input: User selects a shoe brand "Nike"_
_> * Expected output: The search results display all shoes that are made by Nike._
_> * Outcome: Not Implemented yet
_5. Test case: View shoe details when clicked_
_> * Preconditions: The shoe database should exist, and it should have at least one shoe already added._
_> * Input: User clicks on shoe_
_> * Expected: The website will redirect the user to the shoe's page._
_> * Outcome: Not implemented yet
_6. Test case: Filter by shoe color_
_> * Preconditions: The shoe database should exist, and it should have at least one shoe already added._
_> * Input: User selects the color red_
_> * Expected output: The search results display all shoes that are red._
_> * Outcome: Not Implemented yet
_7. Test case: Search for Non-existing Item_
_> * Preconditions: The shoe database should exist, and it should have at least one shoe already added._
_> * Input: User searches or filters for a non-existing item_
_> * Expected output: The search results display an error message, "no matching items found."_
_> * Outcome: Not Implemented yet

# Feature: Login/Registration (Req 3)

1. Test Case: Successful Registration
> * Preconditions: The user database should exist.
> * Input: The user will enter a valid (username), password, and email address. Click on the registration button.
> * Expected output: Verify that the user is redirected to the (login) page and their account is created in the database.
> * Outcome: User is redirected to the login page
2. Test Case: Incorrect Email (Registration/Login)
> * Preconditions: The user database should exist, and may have correct email address stored if registered already.
> * Input: The user will enter an invalid email address (e.g. missing '@' symbol, no domain name, etc.). 
> * Expected output: Verify that the user is notified with an error message stating that the email address is invalid and they should enter a valid one.
> * Outcome: User is notified with an error message labeling the email address entered is invalid
3. Test Case: Incorrect and Case Sensitive Password (Login)
> * Preconditions: The user should have a valid account in the user database.
> * Input: The user will enter an invalid password.
> * Expected output: Verify that the user is notified with an error message stating that the password is invalid and they should enter the valid one.
> * Outcome: User is properly notified
4. Test Case: Weak Password (Registration)
> * Preconditions: The user database should exist.
> * Input: The user will enter a password that does not meet the minimum password requirements (e.g. less than 8 characters, no special characters, etc.). 
> * Expected output: Verify that the user is notified with an error message stating that the password is weak and they should choose a stronger one.
> * Outcome: User is properly notified
5. Test Case: Forgotten Password
> * Preconditions: The user should have a valid account in the user database and a valid email address associated with the account.
> * Input: The user will click on the "forgot password" link on the login page. Enter the email address associated with the account.
> * Expected output: Verify that a password reset link is sent to the email address. Click on the link and enter a new password. Verify that the password is successfully reset and the user can login with the new password.
> * Outcome: User is able to reset their password.
6. Test Case: Successful Login
> * Preconditions: The user should have a valid account in the user database.
> * Input: The user will enter a valid (username), password, and email address. Click on the login button.
> * Expected output: Verify that the user is redirected to the (home) page and logged in.
> * Outcome: User is logged in, and the website reflects this with the greeting message located at the top right.

# Feature: User Account Page (Req 4) 
1. Test Case: User View Information
> * Preconditions: The user should have a valid account in the user database.
> * Input: Navigate to user account page.
> * Expected output: The user should be able to view their cart items, order history, account details, and preferences.
> * Outcome: User is able to access their account page
2. Test Case: Delete Account
> * Preconditions: User is logged in and has a user account.
> * Inputs: Navigate to the "Account Settings" page. Click on the "Delete Account" button. Verify that a confirmation message appears asking the user to confirm that they want to delete their account. Enter valid password. Click on the "Confirm" button to delete the account. Verify that the user is logged out and redirected to the home page.
> * Expected Result: User's account should be deleted and they should be logged out of the website.
> * Outcome: User's account is deleted and they are sent back to the home page.
3. Test Case: Update User Account
> * Preconditions: The user should have a valid account in the user database.
> * Input: Click on the "edit account details" button and make changes to the user's name, email address, or password.
> * Expected output: The user's account details should be updated in the database and reflected on their account page.
> * Outcome: User's details are properly updated.
4. Test Case: Add Items to Cart
> * Preconditions: The shoe database should exist. The user should have a valid account in the user database.
> * Input: Click on the "add to cart" button for an item and navigate to the user's cart page.
> * Expected output: The item should be added to the user's cart and reflected on their cart page.
> * Outcome: User's cart page is updated.
5. Test Case: View Order History
> * Preconditions: The user should have a valid account in the user database, and they should have at least one order in their order history.
> * Input: Navigate to user account page and click on the "order history" button.
> * Expected output: The user should be able to view a list of their previous orders and click on an order to view its details, such as order date, items purchased, and order total.
> * Outcome: User can view their order history.