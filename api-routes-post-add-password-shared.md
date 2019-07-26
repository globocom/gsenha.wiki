### Add a shared password (POST /add/password/shared)

The password will be added in a shared folder specified by the user. 

Method: "/add/password/shared"

Required JSON:

	{"folder":"/Shared/GroupName","group":"group name","name":"Shared Password","passwd":"passwd123","login":"admin","url":"example.com/admin","description":"blablabla"}

* **folder** : folder where the password will be added, must be a shared folder.
* **name** : password's name
* **group** : group name
* **passwd** : the password 
* **login** : login used with the password
* **url** : the url where the password will be used
* **description** : description about the password

The fields **folder**, **group**, **name** and **passwd** are required. 

Usage example:

	$curl -v -H 'Authorization: Bearer XXXXXXXX' -H "Content-Type: application/json" -d '{"folder":"/Shared/GroupName","group":"group name","name":"SharedPassword","passwd":"passwd123","login":"admin", "url":"example.com/admin","description":"blablabla"}' [GSENHA_API]/add/password/shared

Response in case of success:

	HTTP 200 and a JSON:

	{"status":"success","message":"password successfully added"}