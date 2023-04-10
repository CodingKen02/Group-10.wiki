# Feature: Database (Req 1) 
1. Test case: Search by keyword
> * Input: User enters "Nike Air" in the search bar
> * Expected output: The search results display all shoes that have "Nike Air" in their name or description.
> * Outcome:


# Feature: Search (Req 2)

1. Test case: Search by keyword
> * Input: User enters "Nike Air" in the search bar
> * Expected output: The search results display all shoes that have "Nike Air" in their name or description.
> * Outcome:
2. Test case: Filter by price range
> * Input: User selects a price range "low to high" or of $100-$150
> * Expected output: The search results display all shoes that fall within that price range or ascends.
> * Outcome:
3. Test case: Filter by shoe size
> * Input: User selects a shoe size of 9.5
> * Expected output: The search results display all shoes that are available in size 9.5.
> * Outcome:
4. Test case: Filter by shoe brand 
> * Input: User selects a shoe brand "Nike"
> * Expected output: The search results display all shoes that are made by Nike.
> * Outcome:
5. Test case: View shoe details when clicked
> * Input: User clicks on shoe
> * Expected: The website will redirect the user to the shoe's page.
> * Outcome:
6. Test case: Filter by shoe color
> * Input: User selects the color red
> * Expected output: The search results display all shoes that are red.
> * Outcome:
7. Test case: Search for Non-existing Item
> * Input: User searches or filters for a non-existing item
> * Expected output: The search results display an error message, "no matching items found."
> * Outcome:

# Feature: Login/Registration (Req 3)

1. Test Case: Successful Registration
> * Input: The user will enter a valid (username), password, and email address. Click on the registration button.
> * Expected output: Verify that the user is redirected to the (login) page and their account is created in the database.
> * Outcome:
2. Test Case: Incorrect Email (Registration/Login)
> * Input: The user will enter an invalid email address (e.g. missing '@' symbol, no domain name, etc.). 
> * Expected output: Verify that the user is notified with an error message stating that the email address is invalid and they should enter a valid one.
> * Outcome:
3. Test Case: Incorrect and Case Sensitive Password (Login)
> * Input: The user will enter an invalid password.
> * Expected output: Verify that the user is notified with an error message stating that the password is invalid and they should enter the valid one.
> * Outcome:
4. Test Case: Weak Password (Registration)
> * Input: The user will enter a password that does not meet the minimum password requirements (e.g. less than 8 characters, no special characters, etc.). 
> * Expected output: Verify that the user is notified with an error message stating that the password is weak and they should choose a stronger one.
> * Outcome:
5. Test Case: Forgotten Password
> * Input: The user will click on the "forgot password" link on the login page. Enter the email address associated with the account.
> * Expected output: Verify that a password reset link is sent to the email address. Click on the link and enter a new password. Verify that the password is successfully reset and the user can login with the new password.
> * Outcome:
6. Test Case: Successful Login
> * Input: The user will enter a valid (username), password, and email address. Click on the login button.
> * Expected output: Verify that the user is redirected to the (home) page and logged in.
> * Outcome: