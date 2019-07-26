### Get your groups (GET /get/mygroups)

Get the groups you are member of.

Method: "/get/mygroups"

Usage example:

	$curl -vvv -H 'Authorization: Bearer XXXXXXXX' [GSENHA_API]/get/mygroups

Response in case of success:

	HTTP 200 and a JSON:

	{
 	 "Groups": [ 
    	"group1"
  		]
	}