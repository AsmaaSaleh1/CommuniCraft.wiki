### Overview:<br>
The Tool Management API allows users to manage tools within the system. Users can add, edit, retrieve, and delete tools associated with their account. This API provides functionalities for maintaining tool information such as tool name, quantity, and cost.<br>

* ### Add Tool<br>
Endpoint: /api/tool/add-tool/{userID}<br>
Method: POST<br>
Description: Add a tool for a user.<br>
Request Body:<br>
<img src="https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/03b677c1-3a4c-4e0c-a12b-467430b9abb4" alt="Image Description" width="700"><br>

Responses:<br>
201: Tool added successfully.<br>
400: Bad Request - Missing required fields or invalid data format.<br>
409: Conflict - Tool with the same name already exists for this user.<br>
500: Internal server error.<br>
* ### Edit Tool<br>
Endpoint: /api/tool/edit-tool/{toolID}<br>
Method: PUT<br>
Description: Edit tool details.<br>
Request Body:<br>
<img src="https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/bba04d34-345d-490d-a236-8673fef50fa3" alt="Image Description" width="700"><br>
Responses:<br>
201: Tool updated successfully.<br>
400: Bad Request - Missing required fields or invalid data format.<br>
404: Not Found - Tool not found.<br>
409: Conflict - Tool with the new name already exists for this user.<br>
500: Internal server error.<br>
* ### Get Tools<br>
Endpoint: /api/tool/get-tools/{userID}<br>
Method: GET<br>
Description: Get tools for a specific user.<br>
request bodey:<br>
<img src="https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/164c8774-b3ee-460d-be0f-8086a137d6d1" alt="Image Description" width="700"><br>
Responses:<br>
200: Successful operation. Returns an array of tools.<br>
404: Not Found - User not found or no tools found for the user.<br>
500: Internal server error.<br>
* ### Delete Tool<br>
Endpoint: /api/tool/delete-tool/{userID}/{toolID}<br>
Method: DELETE<br>
Description: Delete a specific tool for a user.<br>
body request :<br>
<img src="https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/a7cd2d85-449f-41e3-84cf-3ef6d95968bb" alt="Image Description" width="700"><br>
Responses:<br>
204: Tool deleted successfully.<br>
404: Not Found - Tool not found or not owned by the user.<br>
500: Internal server error.<br>
