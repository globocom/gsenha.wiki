### Add a personal password (POST /add/password/personal)

The password will be added in a personal folder specified by the user.

Method: "/add/password/personal"

Required JSON:

	{"folder":"/Personal/UserName","name":"Senha Pessoal","passwd":"passwd123","login":"admin","url":"example.com/admin","description":"description about the password"}

* **folder** : folder where the password will be added, must be a personal folder.
* **name** : password's name
* **passwd** : the password 
* **login** : login used with the password
* **url** : the url where the password will be used
* **description** : description about the password

The fields **folder**, **name** and **passwd** are required.

Usage example:

	$curl -v -H 'Authorization: Bearer XXXXXXXX' -H "Content-Type: application/json" -d '{"folder":"/Personal/UserName","name":"PersonalPassword","passwd":"passwd123","login":"admin", "url":"example.com/admin","description":"blablabla"}' [GSENHA_API]/add/password/personal

Response in case of success:

	HTTP 200 and a JSON:

	{"status":"success","message":"password successfully added"}