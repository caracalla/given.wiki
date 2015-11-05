- [ ] On signup, send the user an email (via ActionMailer).
- [ ] The email should contain a link to activate the new account.
- [ ] We'll need an activated boolean field on the user table to track the status of user accounts.
- [ ] Accounts should start out deactivated.
- [ ] We should add a check to see if a user is active before logging them in.
- [ ] To activate the accounts, we'll add an activation_token column.
- [ ] In the email, add a URL to /users/activate?activation_token=....
- [ ] Add a custom route for a new action like UsersController#activate.
- [ ] You can use the collection method to do add additional routes to the users resources.
- [ ] This custom controller action, UsersController#activate, should verify that the user clicked the link in their email. If the token in the query string matches with the token in the database, it should activate the account and flip the boolean. Hint: You can use ActiveRecord's toggle method to elegantly flip the value of a boolean attribute.

Bonus II: Admin Accounts

- [ ] Add an admin boolean to the user table.
- [ ] Only admin users should be allowed to create/update/destroy inventory objects or notes.
- [ ] Hide the links from regular users, and make sure to check if someone is an admin using a before filter on admin-only controller actions.
- [ ] Users should be able to destroy their own notes.
- [ ] Start tracking the author of notes to enable this, i.e. notes belong to a user.
- [ ] Add a users index only visible to admin users.
- [ ] Put a button next to each user which, when clicked, makes that user an admin.	