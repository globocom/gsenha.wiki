### Add a password to another group (POST /add/password/shared/external)

The password will be added, by default, in the "External" folder of the other group. The user who added the password will not have access to it. Only the members of the specified group.

Method: "/add/password/shared/external"

Required JSON

	{"name":"test passwd","passwd":"passwd123","login":"admin","url":"example.com/admin","description":"blablabla","group":"group"}

Where:

* **group** : the group the password will be added
* **name** : password's name
* **passwd** : the password
* **login** : login user with the password
* **url** : the url where the password will be used
* **description** : description about the password

The fields **name**, **passwd** and **group** are required.

Usage example:

	$curl -v -H 'Authorization: Bearer XXXXXXXX' -H "Content-Type: application/json" -d '{"group":"groupName","name":"PasswordToAnotherGroup","passwd":"passwd123","login":"admin", "url":"example.com/admin","description":"blablabla"}' [GSENHA_API]/add/password/shared/external

Response in case of success:

	HTTP 200 and a JSON:

	{"status":"success","message":"password successfully added to group"} 