### Overview:
The Material Management API provides endpoints to manage materials for users. It allows adding, editing, getting, and deleting materials based on user ID and material ID.

* ###   Add Material<br>
Endpoint: /api/material/add-material/{userID}<br>
Method: POST<br>
Description: Add a material for a user.<br>
Parameters:<br>
userID (path, required): The ID of the user to add the material for.<br>
Request Body:<br>
<img src="https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/2192f21c-1585-44d7-831a-f2fc81f218fd" width="700"><br>
Responses:<br>
201: Material added successfully.<br>
400: Bad Request - Missing required fields or invalid data format.<br>
409: Conflict - Material with the same name already exists for this user.<br>
500: Internal server error.<br>
* ### Edit Material<br>
Endpoint: /api/material/edit-material/{materialID}<br>
Method: PUT<br>
Description: Edit material details.<br>
Parameters:<br>
materialID (path, required): The ID of the material to edit.<br>
Request Body:<br>
<img src="https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/6b76d134-d1de-46f0-80f5-fd23b7a2cbd5" width="700"><br>
Responses:<br>
200: Material updated successfully.<br>
400: Bad Request - Missing required fields or invalid data format.<br>
404: Not Found - Material not found.<br>
409: Conflict - Material with the new name already exists for this user.<br>
500: Internal server error.<br>
* ### Get Materials<br>
Endpoint: /api/material/get-materials/{userID}<br>
Method: GET<br>
Description: Get materials for a specific user.<br>
Parameters:<br>
userID (path, required): The ID of the user to retrieve materials for.<br>
body request:<br>
<img src="https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/49acc917-d449-4671-91c8-e04611b88c93" width="700"><br>
Responses:<br>
200: Successful operation.<br>
404: Not Found - User not found or no materials found for the user.<br>
500: Internal server error.<br>
* ### Delete Material<br>
Endpoint: /api/material/delete-material/{userID}/{materialID}<br>
Method: DELETE<br>
Description: Delete a specific material for a user.<br>
Parameters:<br>
userID (path, required): The ID of the user who owns the material.<br>
materialID (path, required): The ID of the material to delete.<br>
request body:<br>
<img src="https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/fe9f6ab3-eaac-44fa-8be1-ffeaa7e6d4da" width="700"><br>
Responses:<br>
204: Material deleted successfully.<br>
404: Not Found - Material not found or not owned by the user.<br>
500: Internal server error.<br>
