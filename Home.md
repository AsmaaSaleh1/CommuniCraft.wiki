### Welcome to the CommuniCraft wiki!

***
### **Project Structure**
* bin: sets up an HTTP server for the CommuniCraft application, handles port configuration, error handling, and listening events.
* Modals folder: initializes a Sequelize instance using the provided database configuration and exports it, allowing other parts of the application to use Sequelize methods and models to interact with the specified MySQL database.
* Middle ware Folder: This folder is defines an authentication middleware function that checks if the user is authenticated before allowing access to protected routes. If the user is not authenticated, it returns a 401 Unauthorized response.

* Models Folder:  This folder has many file to define a Sequelize model for  entities in a Node.js application using Sequelize ,entity we have (Material,project,project_material,project-tool,skill,task,tool,user)and has setup code to  findjob.api as external api 
* routes Folder: In this folder, functions required for each feature are defined.
app.js file: this setup initializes an Express.js application with middleware for handling various types of requests and routes to handle different parts of your backend functionality, including user management, project management, task management, job search, and more.
* Swagger file : this code sets up Swagger documentation for your Express.js API based on the provided OpenAPI specification. It serves the Swagger UI at /docs for interactive API documentation and exposes the API documentation in JSON format at /docs.json.

***
![1](https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/0ce527b2-24b4-4e63-8197-e08d51fa7eaa)

***

### Tools and Technologies.
* Mysql
* Node.js
* Xampp
* Swagger

***
### Running the Application
* start: Uses node to run www.js for development, automatically restarting the server upon file changes.
* test: APIs, methods, req, res, and all other functionalities were tested using POSTAMN
