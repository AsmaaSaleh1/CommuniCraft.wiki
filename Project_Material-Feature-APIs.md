 ### Overview
This documentation covers a set of APIs designed for managing materials in projects. The APIs allow users to add, edit, retrieve, and delete materials associated with specific projects. These endpoints facilitate efficient management of project resources and tracking of material usage within projects<br>

* ### Add Material to Project API<br>
This API endpoint is used to add a material to a specific project and if this material is in  project it will update the material quantity depent in what you add( also update done on user material to subetract quantity that buy to this project >>user has 5 from this material and project need 3 so user update to have 2).<br>
URL: /api/projects/{projectID}/materials/add/{materialID}<br>
Method: POST<br>
Parameters<br>
projectID (integer, required): The ID of the project to add the material to.<br>
materialID (integer, required): The ID of the material to add to the project.<br>
Request Body:<br>
quantityUsed (integer, minimum: 1, required): The quantity of the material used in the project.<br>
<img src="https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/53f7e408-db12-424e-9a34-a3fa5345878b" width="700"><br>
Responses<br>
200: Material added to project successfully.<br>
400: Bad Request - Invalid quantity or insufficient quantity of the material available.<br>
404: Not Found - Project or material not found.<br>
500: Internal Server Error - Something went wrong on the server side.<br>
Code Explanation<br>
The router.post('/:projectID/materials/add/:materialID', async (req, res) => { ... }) function handles adding a material to a project. It validates the input, updates the material quantity, and sends the appropriate response.

* ### Edit Material in Project API<br>
This API endpoint is used to edit the quantity of a material in a specific project.<br>
URL: /api/projects/{projectID}/materials/edit/{materialID}<br>
Method: PUT<br>
Parameters<br>
projectID (integer, required): The ID of the project containing the material.<br>
materialID (integer, required): The ID of the material to edit in the project.<br>
Request Body<br>
quantityUsed (integer, minimum: 1, required): The new quantity of the material used in the project.<br>
<img src="https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/83bbfe12-831b-4c87-8210-42b7348f2ebc" width="700"><br>
Responses<br>
200: Material quantity updated in project successfully.<br>
400: Bad Request - Invalid quantity or insufficient quantity of the material available.<br>
404: Not Found - Project material or material not found.<br>
500: Internal Server Error - Something went wrong on the server side.<br>
Code Explanation<br>
The router.put('/:projectID/materials/edit/:materialID', async (req, res) => { ... }) function handles editing the quantity of a material in a project. It validates the input, updates the material quantity, and sends the appropriate response.

* ### Get Materials in Project API<br>
This API endpoint is used to retrieve all materials in a specific project.<br>
URL: /api/projects/{projectID}/materials/get<br>
Method: GET<br>
Parameters<br>
projectID (integer, required): The ID of the project to get materials from.<br>
<img src="https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/32f4d512-03b0-4c3d-b8c5-abb54430cf56" width="700"><br>
Responses<br>
200: Successful operation. Materials in the project retrieved.<br>
404: Not Found - Project materials not found.<br>
500: Internal Server Error - Failed to retrieve project materials.<br>
Code Explanation<br>
The router.get('/:projectID/materials/get', async (req, res) => { ... }) function retrieves all materials in a project and sends the appropriate response.<br>

* ### Delete Material from Project API<br>
This API endpoint is used to delete a material from a specific project.<br>
URL: /api/projects/{projectID}/materials/delete/{materialID}<br>
Method: DELETE<br>
Parameters<br>
projectID (integer, required): The ID of the project from which the material will be deleted.<br>
materialID (integer, required): The ID of the material to be deleted from the project.<br>
<img src="https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/60a6114c-4275-405f-b7d3-0dd888066b42" width="700"><br>
Responses<br>
200: Successful operation. Material deleted from the project.<br>
404: Not Found - Project material not found.<br>
500: Internal Server Error - Failed to delete project material.<br>