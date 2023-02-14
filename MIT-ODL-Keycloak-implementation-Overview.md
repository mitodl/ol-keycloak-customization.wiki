This page serves to provide an overview of the functional and technical aspects of the Keycloak implementation for MIT ODL.

# Functional overview
## Keycloak and client attributed functionality
The diagram below shows a primitive overview of which applications a user will interface with when performing different functions.

![Screenshot 2023-02-14 at 12 12 46](https://user-images.githubusercontent.com/8311573/218808909-45823ed8-481a-4d8d-b921-adf5f3c1471f.png)

**Function descriptions**
* Login: Users most commonly initiate a login request from client applications such as MITxOnline or MIT Bootcamps.  Users are also able to launch client applications from the Keycloak user dashboard.
* Logout: Users most commonly initiate a logout request from client applications such as MITxOnline or MIT Bootcamps.  Users are also able to end their Keycloak session from the Keycloak user dashboard which ultimately will log them out of accessing any client applications.
* User Updates: Client applications are able to update user profile data in Keycloak through API requests sent, on behalf of the user, to the Keycloak Account Management API.  Access to this API is limited for each user such that users are only able to update their own account's information, not the accounts of others.
* Authorization: Determining whether a user is able to access administrative and staff screens is done by the client applications based on the user's role information which is received from Keycloak after a user authenticates.
* User Management: Deactivating, assigning administrative roles, and updating user information is managed through Keycloak via the Administrative console.
* User Updates: Users can update their information by accessing the Keycloak Account pages.
* Password Reset: Users can reset their passwords via the Keycloak login page.  Users will be sent a password reset email with a link which allows them to reset their password.
* Sign up: Users can register new accounts through the Keycloak registration process.
* Authentication: Users login via their Keycloak username or email address and password, or choose to authenticate via Touchstone which is shown as an option on the Keycloak login screen.
