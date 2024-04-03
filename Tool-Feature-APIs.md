### Overview:<br>
The Tool Management API allows users to manage tools within the system. Users can add, edit, retrieve, and delete tools associated with their account. This API provides functionalities for maintaining tool information such as tool name, quantity, and cost.

1. Add Tool
Endpoint: /api/tool/add-tool/{userID}
Method: POST
Description: Add a tool for a user.
Request Body:
toolName (string, required): The name of the tool to add.
quantity (integer, required): The quantity of the tool to add.
cost (integer): The cost of the tool (optional).
Responses:
201: Tool added successfully.
400: Bad Request - Missing required fields or invalid data format.
409: Conflict - Tool with the same name already exists for this user.
500: Internal server error.
2. Edit Tool
Endpoint: /api/tool/edit-tool/{toolID}
Method: PUT
Description: Edit tool details.
Request Body:
toolName (string): The new name for the tool.
quantity (integer): The new quantity for the tool.
cost (integer): The new cost of the tool.
Responses:
201: Tool updated successfully.
400: Bad Request - Missing required fields or invalid data format.
404: Not Found - Tool not found.
409: Conflict - Tool with the new name already exists for this user.
500: Internal server error.
3. Get Tools
Endpoint: /api/tool/get-tools/{userID}
Method: GET
Description: Get tools for a specific user.
Responses:
200: Successful operation. Returns an array of tools.
404: Not Found - User not found or no tools found for the user.
500: Internal server error.
4. Delete Tool
Endpoint: /api/tool/delete-tool/{userID}/{toolID}
Method: DELETE
Description: Delete a specific tool for a user.
Responses:
204: Tool deleted successfully.
404: Not Found - Tool not found or not owned by the user.
500: Internal server error.
These sections provide a structured overview of the API and its endpoints, making it easier for developers to understand and use the tool management functionalities.