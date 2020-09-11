**User Story 1:**
As an end user, I want to be able to make a unique account and be able to login to that account.

* Have an html gui for user to interact/input with
* Link (credentials) data base to application to store input for new account
* Cross check potential username and password for new account to make sure it doesn’t exist
* Save user input to data base so user can login with created credentials


**User Story 2:**
As an end user, I want to be able check my mail.

* Have an html gui for user to interact with
* Link (email) data base to application to retrieve any emails that are in the user's inbox
* Display emails on gui

**User Story 3:**
As an end user, I want to be able send mail.

* Have an html gui that contains a button to compose mail
* Have an html gui to input the recipient user's email address, input text into for the email subject, input text for the email contents, contains a button to upload files with, and contains a button to send the email.
* Link (email) data base to application to upload composed email to and send to correct recipient

**User Story 4:**
As an end user, I want to be able to logout of my account.

* Have an html gui that contains a button to logout
* Return user to login gui (pre requisite)
* Display logout was successful

**User Story 5:**
As an end user, I want to be able to search through my emails.

* Have an html gui with text box to give specification on what the user wants to search for
* Loop each keyword given through search and sorting method to search email subjects for a matching keyword
* Display all emails with matching keyword in subject line in html gui