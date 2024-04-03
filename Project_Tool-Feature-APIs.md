###  overview
The Project Tools Controller API provides endpoints to manage tools within projects in a project management system. These endpoints allow users to add, edit, get, and delete tools associated with specific projects. Below is an overview of the available endpoints and their functionalities:

* ### Add Tool to Project Endpoint:<br>
Route: /api/projects/{projectID}/tools/add/{toolID}<br>
Method: POST<br>
Summary: Adds a tool to the specified project.<br>
Parameters:<br>
projectID: The ID of the project to add the tool to.<br>
toolID: The ID of the tool to add to the project.<br>
Request Body:<br>
quantityUsed: The quantity of the tool used in the project (must be greater than zero).<br>
<img src="https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/afd73439-3a78-4d7d-a036-bf5dca2603fa" width="700"><br>
Responses:<br>
200: Tool added to the project successfully.<br>
400: Bad Request - Invalid quantity or insufficient quantity of the tool available.<br>
404: Not Found - Project or tool not found.<br>
500: Internal Server Error - Something went wrong on the server side.<br>

* ### Edit Tool Quantity in Project Endpoint:<br>
Route: /api/projects/{projectID}/tools/edit/{toolID}<br>
Method: PUT<br>
Summary: Edits the quantity of a tool used in the project.<br>
Parameters:<br>
projectID: The ID of the project containing the tool.<br>
toolID: The ID of the tool to edit in the project.<br>
Request Body:<br>
quantityUsed: The new quantity of the tool used in the project.<br>
<img src="https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/166b220c-2539-4943-bc37-865fef781139" width="700"><br>
Responses:<br>
200: Tool quantity updated in the project successfully.<br>
400: Bad Request - Invalid quantity or insufficient quantity of the tool available.<br>
404: Not Found - Project tool or tool not found.<br>
500: Internal Server Error - Something went wrong on the server side.<br>

* ### Delete Tool from Project Endpoint:<br>
Route: /api/projects/{projectID}/tools/delete/{toolID}<br>
Method: DELETE<br>
Summary: Deletes a tool from the specified project.<br>
Parameters:<br>
projectID: The ID of the project from which the tool will be deleted.<br>
toolID: The ID of the tool to be deleted from the project.<br>
<img src="https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/f100fbca-cb25-44ca-9dd5-5931cae4354d" width="700"><br>

Responses:<br>
200: Successful operation. Tool deleted from the project.<br>
404: Not Found - Project tool not found.<br>
500: Internal Server Error - Failed to delete project tool.<br>

* ### Get Tools in Project Endpoint:<br>
Route: /api/projects/{projectID}/tools/get<br>
Method: GET<br>
Summary: Retrieves tool details for a specific project.<br>
Parameters:<br>
projectID: The ID of the project to fetch tools for.<br>
<img src="https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/db5ba504-c21f-4053-a432-3148e04e410d" width="700"><br>
Responses:<br>
200: Successful operation. Returns an array of tool objects with details such as tool name, cost, tool ID, user ID, and quantity used.<br>
400: Bad Request - Missing project ID or invalid data format.<br>
404: Not Found - Project not found or no tools found for the project.<br>
500: Internal Server Error - Failed to fetch tool details.<br>