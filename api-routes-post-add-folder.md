### Add a folder (POST /add/folder)

Add a subfolder. You can not add a root folder. 

Method: "/add/folder"

Required JSON:

	{"path":"pathFolder","name":"folderName"}

Where:

* **path**: it is the path where the folder will be added
* **name**: folder's name

All fields are required.

OBS: To know all available paths use the method /get/folders . 

Usage example:

	$curl -v -H 'Authorization: Bearer XXXXXXXX' -H "Content-Type: application/json" -d '{"path":"/Personal/User","name":"FolderName"}' [GSENHA_API]/add/folder

Response in case of success:

	{"status":"success","message":"Folder successfully added"}