### Get all groups (GET /get/groups)

Useful when adding a password to a group you are not member of. 

Method: "/get/groups"

Usage example:

	$curl -v -H 'Authorization: Bearer XXXXXXXX' [GSENHA_API]/get/groups

Response in case of success:

	HTTP 200 and a JSON:

	{
 	 "Groups": [
    	"group1", 
    	"group2", 
    	"group3", 
    	"group4", 
    	"group5"
  		]
	}