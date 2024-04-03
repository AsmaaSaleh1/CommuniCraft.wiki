### Overview:<br>
This API manages projects, including adding, editing, getting, and deleting projects, as well as retrieving project details and managing project status based on task completion.<br>

* ### Add a Project<br>
Route: POST /api/project/add-project/{creatorID}<br>
Description: create  a project for a user(owner to this project).<br>
Parameters:<br>
creatorID: The ID of the user who created the project.<br>
Request Body:<br>
<img src="https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/14044f96-62d7-45e4-a8f7-d4e15bf5f705" width="700"><br>
Responses:<br>
201: Project added successfully.<br>
400: Bad Request - Missing required fields or invalid data format.<br>
409: Conflict - Project with the same title already exists for this user.<br>
500: Internal server error.<br>

* ### Edit Project<br>
Route: PUT /api/project/edit-project/{projectID}<br>
Description: Edit project details.<br>
Parameters:<br>
projectID: The ID of the project to edit.<br>
Request Body:<br>
<img src="https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/7775f184-cfe8-4bf3-b8bf-dd606460bb71" width="700"><br>
Responses:<br>
200: Project updated successfully.<br>
400: Bad Request - Missing required fields or invalid data format.<br>
404: Not Found - Project not found.<br>
409: Conflict - Another project with the same title already exists.<br>
500: Internal server error.<br>

* ### Get Project<br>
Route: GET /api/project/get-project/{projectID}<br>
Description: Get specific project details.<br>
Parameters:<br>
projectID: The ID of the project to retrieve details for.<br>
request body:<br>
<img src="https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/4fc31a64-b231-40eb-b2d1-90639b8196f1" width="700"><br>
Responses:<br>
200: Successful operation.<br>
404: Not Found - Project not found.<br>
500: Internal server error.<br>

* ### Get Projects by Creator ID<br>
Route: GET /api/project/get-projects/{creatorID}<br>
Description: Get all project to his/her creater by creator ID.<br>
Parameters:<br>
creatorID: The ID of the creator to retrieve projects for.<br>
request body:<br>
<img src="https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/fd014fb4-989a-4baa-894c-2a2d22871202" width="700"><br>
Responses:<br>
200: Successful operation.<br>
404: Not Found - No projects found for the specified creator.<br>
500: Internal server error.<br>

* ### Delete Project
Route: DELETE /api/project/delete-project/{creatorID}/{projectID}<br>
Description: Delete a specific project for a creator.<br>
Parameters:<br>
creatorID: The ID of the creator who owns the project.<br>
projectID: The ID of the project to delete.<br>
request body:<br>
<img src="https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/78905390-11c6-47bd-8ccb-e6f99edc68ba" width="700"><br>
Responses:<br>
204: Project deleted successfully.<br>
404: Not Found - Project not found or not owned by the specified creator.<br>
500: Internal server error.<br>

* ### Update Project Status
Route: PUT /api/project/update-status/{projectID}<br>
Description: Update project status based on task completion (check all tasl to this project if it completed then this project is completed).<br>
Parameters:<br>
projectID: The ID of the project to update.<br>
request body:<br>
<img src="https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/0b5ca2c8-6903-4bd6-84d3-67bd7d86336d" width="700"><br>
Responses:<br>
200: Project status updated successfully.<br>
404: Not Found - Project not found.<br>
500: Internal server error.<br>

* ### Get Completed Projects<br>
Route: GET /api/project/completed-projects<br>
Description: Get all completed projects to be ready for sale in stores.<br>
request body:<br>
<img src="https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/6fbb3885-a84c-4ec2-a63a-949ed595d1ab" width="700"><br>
Responses:<br>
200: Successful operation.<br>
500: Internal server error.<br>


* ### Get all workers in a project owned by the specified user<br>
Route: Get/projectuser/{projectID}/creater/{userID}<br>
description: This endpoint retrieves all workers in a project owned by the specified user and there tasks.<br>
Parameters:<br>
{projectID} (integer, required): The ID of the project.<br>
{userID} (integer, required): The ID of the user who owns the project.<br>
request body:<br>
<img src="https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/6223c7c7-7954-4308-8b35-afaf374949e2" width="700"><br>
Responses:<br>
200 OK: Successful operation<br>
404 Not Found: Project not found or user is not the creator of the project<br>
500 Internal Server Error: Internal server error<br>

* ### Get users with tasks in the same project as the specified user<br>
Route: /userinproject/{projectID}/users/{userID}<br>
description: This endpoint retrieves users with tasks in the same project as the specified user(useres how work with spicific user in same project this easly communication process and control project with each other ).<br>
Parameters:<br>
{projectID} (integer, path, required): The ID of the project.<br>
{userID} (integer, path, required): The ID of the user to check for tasks in the project.<br>
request body:<br>
<img src="https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/c879a806-c786-4a87-9ed3-c1820e1d2ce0" width="700"><br>
Responses:<br>
200 OK: Successful operation<br>
403 Forbidden: You are not authorized to access this information(you are not a user in this project to search to other user)<br>
404 Not Found: Project not found<br>
500 Internal Server Error: Internal server error<br>