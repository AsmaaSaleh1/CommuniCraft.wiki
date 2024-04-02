### Overview
This API provides functionalities for user management, including user signup, login, editing user information, getting user details, and deleting a user. It integrates JWT token generation for authentication, bcrypt for password hashing, Sequelize for database integration, and validator for input validation.
* User Signup<br>
Endpoint: POST /users/signup<br>
Description: Sign up as a new user.<br>
<img src="https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/093df76b-df98-4392-ac89-676b45326cef" alt="Image Description" width="700">

Responses:<br>
201: User signed up successfully<br>
400: Bad Request - Missing required fields or invalid data format<br>
401: Unauthorized - Invalid email format<br>
403: Forbidden - Email already exists<br>
500: Internal server error<br>

* User Login
Endpoint: POST /api/user/login
Description: Login as a user.
Request Body:
json
Copy code
{
  "email": "user@example.com",
  "password": "password123"
}
Responses:
200: Login successful
400: Bad Request - Missing required fields or invalid data format
401: Unauthorized - Invalid email or password
404: Not Found - User not found
500: Internal server error
* Edit User Information
Endpoint: PUT /api/user/edit-user/{userID}
Description: Edit user information.
Parameters:
userID: The ID of the user to edit.
Request Body: (at least one of userName, interests, or location must be provided)
json
Copy code
{
  "userName": "updated_username",
  "interests": "updated_interests",
  "location": "Updated City"
}
Responses:
200: User information updated successfully
400: Bad Request - At least one of userName, interests, or location must be provided
404: Not Found - User not found
500: Internal server error
* Get User Details
Endpoint: GET /api/user/get-user/{userID}
Description: Get user details.
Parameters:
userID: The ID of the user to retrieve details for.
Responses:
200: Successful operation
404: Not Found - User not found
500: Internal server error
* Delete User
Endpoint: DELETE /api/user/delete-user/{userID}
Description: Delete a user and all related data.
Parameters:
userID: The ID of the user to delete.
Responses:
204: User and related data deleted successfully
404: Not Found - User not found
500: Internal server error
This documentation provides a comprehensive guide to using the API endpoints for user management. Adjust the request bodies and responses as needed for your specific implementation.