* ###  Project Library: <br>
A curated collection of craft projects ranging from beginner to advanced, categorized by skills, materials, and group size. (this done at project,project_Material feature api files)<br>
description:<br>
each project has projectID,title,description,groupSize,difficulty with options[easy,medium, and hard],category: with options[textile crafts,paper crafts, wood crafts, metal crafts, ceramics and pottery, glass crafts, jewelry making, mixed media crafts],
creatorID,cost,isCompleted and has many material ,tool to make it .<br>
you can create,get,update,delete, your own project and add,edit,get,delete tool,material to this project 

* ### Skill Matching: <br>
Users create profiles showcasing their craft skills and interests, facilitating connections with others seeking collaborators. (this done at user,skill feature api files )<br>
description:<br>
in user you can create acount,login,edit,delet .each user has  userID,userName,email,password,interests,location.and has many skilles [user can add ,get,update,delet skilles to him/her self.user can find other user with spicific skills this to facilitating connections with others seeking collaborators ]

* ### Collaborative Planning: <br>
Integrated communication tools and project planning features allow teams to coordinate, share ideas, and assign tasks. <br>(this done at task,project  feature api files)<br>
description:<br>
owner to project can assign task to user and track this task and find what user do in each task<br> ,
worker in project can find all other user how work with them in  project and some inforamtion  about them to easly communicate<br>,
project has many task for each task the worker can make comment to his task and other worker in same project can see this comment so this make communication ,share idea easly<br>

* ### Resource Sharing: <br>
Users can list available materials and tools, promoting resourcefulness and reducing individual costs.<br> (this done at tool,material feature api files)<br>
description:<br>
each user can add,update,delete,get all tool,material that he/she has 

* ### Showcase and Sharing:<br> 
The platform facilitates sharing finished projects, fostering community engagement, and inspiring others. (this done at project feature api files )<br>
description:<br>
user can search about finished project that he can buy from them or owner to many project can find which project is done to allowed to be sold in stores 