### Overview <br>
The Skill Management API provides endpoints to manage skills for users within the CommuniCraft platform. Skills can be added, edited, retrieved, and deleted, offering seamless integration for skill management functionalities.<br>

* ### Add Skill:<br>
URL: /api/skill/add-skill/{userID}<br>
Method: POST<br>
Summary: Add a skill for a user.<br>
Parameters:<br>
userID (path parameter): The ID of the user to add the skill for.<br>
Request Body:<br>
<img src="https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/e8ba1752-40a1-4701-9f02-5b4be2d6caab" width="700">
Responses:<br>
201: Skill added successfully<br>
400: Bad Request - Missing required fields or invalid data format.<br>
409: Conflict - Skill with the same name already exists for this user.<br>
500: Internal server error.<br>

* ### Edit Skill <br>
URL: /api/skill/edit-skill/{skillID}<br>
Method: PUT<br>
Summary: Edit skill details.<br>
Parameters:<br>
skillID (path parameter): The ID of the skill to edit.<br>
Request Body:<br>
<img src="https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/b549afaf-fbf3-4174-92ab-21b8de74966c" width="700">
Responses:<br>
201: Skill updated successfully<br>
400: Bad Request - Missing required fields or invalid data format.<br>
404: Not Found - Skill not found.<br>
409: Conflict - Skill with the new name already exists for this user.<br>
500: Internal server error.<br>

* ### Get Skills <br>
URL: /api/skill/get-skills/{userID}<br>
Method: GET<br>
Summary: Get skills for a specific user.<br>
Parameters:<br>
userID (path parameter): The ID of the user to retrieve skills for.<br>
body request:<br>
<img src="https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/74fd6987-c197-4b6e-b0c2-58921432133b" width="700">

Responses:<br>
200: Successful operation<br>
404: Not Found - User not found or no skills found for the user.<br>
500: Internal server error.<br>

* ### Delete Skill Endpoint:<br>
URL: /api/skill/delete-skill/{userID}/{skillID}<br>
Method: DELETE<br>
Summary: Delete a specific skill for a user.<br>
Parameters:<br>
userID (path parameter): The ID of the user who owns the skill.<br>
skillID (path parameter): The ID of the skill to delete.<br>
request body:<br>
<img src="https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/9eb33874-4af4-469b-b69e-aace5d7083d2" width="700"><br>
Responses:<br>
204: Skill deleted successfully<br>
404: Not Found - Skill not found or not owned by the user.<br>
500: Internal server error.<br>

* ### get all Users with specific Skill<br>
URL:/api/skills/{skillName}<br>
methid:GET <br>
Description:This endpoint retrieves information about users who possess a specific skill to work or employ them  .<br>
Parameters:skillName (required): The name of the skill to search for.<br>
body request:<br>
<img src="https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/bcc57e88-35d9-415c-9d75-c5bc25190c4b" width="700"><br>
Responses:<br>
200 OK: Successful operation. Returns an array of user objects.<br>
400 Bad Request: Missing or invalid skillName parameter.<br>
500 Internal Server Error: An error occurred on the server.<br>
