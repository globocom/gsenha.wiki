### Delete a folder (POST /delete/folder)

Required JSON:

	{"folder":"FolderName"}

OBS: It is only possible to delete empty folders.

Usage example:

	$curl -v -H 'Authorization: Bearer XXXXXXXX' -H 'Content-Type: application/json' -d '{"folder":"FolderName"}' [GSENHA_API]/add/folder

Response in case of success:

	{"status":"success","message":"Folder successfully deleted"}	