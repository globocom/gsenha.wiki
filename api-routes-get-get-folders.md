### Get your folders (GET /get/folders)

Get your folders, and the shared folders you have access.

Method: "/get/folders"

Usage example:

	$curl -vvv -H 'Authorization: Bearer XXXXXXXX' [GSENHA_API]/get/folders

Response in case of success:

	HTTP 200 and a JSON:

	{
  	"Group Folders": [
    		"/Shared/group1", 
    		"/Shared/group2"
  		], 
  	"Personal Folders": [
    		"/Personal/Leopoldo"
  		]
	}