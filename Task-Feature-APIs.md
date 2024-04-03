### Overview<br>
The Task Management API is designed to facilitate the management of tasks within projects for efficient collaboration and organization. It allows users to perform various operations such as adding, editing, getting, and deleting tasks associated with specific users and projects.<br>
* ### Add Task Endpoint<br>
URL: (/api/task/add-task/{userID}/{projectID})<br>
Summary: Add a task for a user in a project.<br>
Method: POST<br>
Parameters:<br>
userID (integer, required): The ID of the user to add the task for.<br>
projectID (integer, required): The ID of the project to add the task to.<br>
Request Body:<br>
<img src="https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/fbb10f23-06dc-4cf1-b6fe-159f2d014479" width="700" alt="Image"><br>

Responses:<br>
201: Task added successfully.<br>
400: Bad Request - Missing required fields or invalid data format.<br>
404: Not Found - User or project not found.<br>
500: Internal server error.<br>

* ### Edit Task Endpoint <br>
URL:(/api/task/edit-task/{taskID}):<br>
Summary: Edit task details.<br>
Method: PUT<br>
Parameters:<br>
taskID (integer, required): The ID of the task to edit.<br>
Request Body:<br>
<img src="https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/ce51cce2-a7b3-47a7-81e5-4780928cfedb" width="700" alt="Image"><br>
Responses:<br>
201: Task updated successfully.<br>
400: Bad Request - Missing required fields or invalid data format.<br>
404: Not Found - Task not found.<br>
500: Internal server error.<br>

* ### Get Tasks Endpoint <br>
URL:(/api/task/get-tasks/{userID}/{projectID}):<br>
Summary: Get tasks for a specific user and project.<br>
Method: GET<br>
Parameters:<br>
userID (integer, required): The ID of the user to retrieve tasks for.<br>
projectID (integer, required): The ID of the project to retrieve tasks for.<br>
request body:<br>
<img src="https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/dd37e355-516d-4407-8ba1-677cca033910" width="700" alt="Image"><br>
or if the user has many task in same project <br>
<img src="https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/75952105-26aa-48ba-bd21-bf28f689d419" width="700" alt="Image"><br>
Responses:<br>
200: Successful operation. Returns an array of tasks.<br>
404: Not Found - User or project not found or no tasks found for the user and project.<br>
500: Internal server error.<br>

* ### Get Tasks by User Endpoint<br>
URL: (/api/task/get-taskuser/{userID}):<br>
Summary: Get tasks for a specific user.<br>
Method: GET<br>
Parameters:<br>
userID (integer, required): The ID of the user to retrieve tasks for.<br>
request body:<br>
<img src="https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/b81aefa9-623b-43b5-a7dd-24486d885807" width="700" alt="Image"><br>
Responses:<br>
200: Successful operation. Returns an array of tasks.<br>
404: Not Found - User not found or no tasks found for the user.<br>
500: Internal server error.<br>

* ### Get Tasks by Project Endpoint<br>
URL: (/api/task/get-taskproject/{projectID}):<br>
Summary: Get tasks for a specific project.<br>
Method: GET<br>
Parameters:<br>
projectID (integer, required): The ID of the project to retrieve tasks for.<br>
request body:<br>
<img src="https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/4cc83c77-e052-446f-bc8c-2894e3b0496c" width="700" alt="Image"><br>
Responses:<br>
200: Successful operation. Returns an array of tasks.<br>
404: Not Found - Project not found or no tasks found for the project.<br>
500: Internal server error.<br>

* ### Delete Task Endpoint<br>
URL: (/api/task/delete-task/{taskID}):<br>
Summary: Delete a specific task.<br>
Method: DELETE<br>
Parameters:<br>
taskID (integer, required): The ID of the task to delete.<br>
request body :<br>
<img src="https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/50748ddd-a368-4372-87d0-e3f641cefc06" width="700" alt="Image"><br>
Responses:<br>
204: Task deleted successfully.<br>
404: Not Found - Task not found.<br>
500: Internal server error.<br>