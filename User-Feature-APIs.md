### Overview
This API provides functionalities for user management, including user signup, login, editing user information, getting user details, and deleting a user. It integrates JWT token generation for authentication, bcrypt for password hashing, Sequelize for database integration, and validator for input validation.
* ### User Signup<br>
Endpoint: POST /users/signup<br>
Description: Sign up as a new user.<br>
Request Body:<br>
<img src="https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/093df76b-df98-4392-ac89-676b45326cef" alt="Image Description" width="700"><br>
Responses:<br>
201: User signed up successfully<br>
400: Bad Request - Missing required fields or invalid data format<br>
401: Unauthorized - Invalid email format<br>
403: Forbidden - Email already exists<br>
500: Internal server error<br>

* ### User Login<br>
Endpoint: POST /api/user/login<br>
Description: Login as a user.<br>
Request Body:<br>
<img src="https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/ee4d3e38-35c1-482a-bb30-f24856ef138f" alt="Image Description" width="700"><br>
Responses:<br>
200: Login successful<br>
400: Bad Request - Missing required fields or invalid data format<br>
401: Unauthorized - Invalid email or password<br>
404: Not Found - User not found<br>
500: Internal server error<br>

* ### Edit User Information<br>
Endpoint: PUT /api/users/edit-user/{userID}<br>
Description: Edit user information.<br>
Parameters:<br>
userID: The ID of the user to edit.<br>
Request Body: (at least one of userName, interests, or location must be provided)<br>
<img src="https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/d34cfd3a-231f-4a2c-8ad4-1f34fe78ea7b" alt="Image Description" width="700"><br>
Responses:<br>
200: User information updated successfully<br>
400: Bad Request - At least one of userName, interests, or location must be provided<br>
404: Not Found - User not found<br>
500: Internal server error<br>

* ### Get User Details<br>
Endpoint: GET /api/user/get-user/{userID}<br>
Description: Get user details.<br>
Parameters:<br>
userID: The ID of the user to retrieve details for.<br>
body request:<br>
<img src="https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/0b492714-5efa-428e-bf5d-9c817d18a1b7" alt="Image Description" width="700"><br>
Responses:<br>
200: Successful operation<br>
404: Not Found - User not found<br>
500: Internal server error<br>
* ### Delete User<br>
Endpoint: DELETE /api/user/delete-user/{userID}<br>
Description: Delete a user and all related data.<br>
Parameters:<br>
userID: The ID of the user to delete.<br>
body request:<br>
<img src="https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/f70cd2d6-f26a-4e06-8a76-0d48f9e77dfa" alt="Image Description" width="700"><br>
Responses:<br>
204: User and related data deleted successfully<br>
404: Not Found - User not found<br>
500: Internal server error<br>
