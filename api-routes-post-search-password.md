### Get a specific password (POST /search/password)

Get a specific password given its name and folder. 

Method: "/search/password"

Required JSON:

	{"folder":"/Personal/User","name":"FolderName"}

Usage example:

	$curl -vvv -H 'Authorization: Bearer XXXXXXXX' -H "Content-Type: application/json" -d '{"folder":"/Personal/User","name":"Passwd Name"}' [GSENHA_API]/search/password

Response in case of success:

	{"status":"success","password":{"name":"nome","passwd":"passwd123","url":"url","login":"login","description":"description"}}
