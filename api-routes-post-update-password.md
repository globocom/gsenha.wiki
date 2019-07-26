### Update a password (POST /update/password) 

Method: "/update/password"

Required JSON:

	{"id":"1","passwd":"passswd123","url":"example.com/admin","login":"admin","name":"PasswdName","description":"blablabla"}

Obs: The "id" field is required, the others will be updated if informed.

Usage example:

	$curl -vvv -H 'Authorization: Bearer XXXXXXXX' -H "Content-Type: application/json" -d '{"id":"1","passwd":"passd456","url":"example.com/admin","login":"root","name":"other Name","description":"blablabla2"}' [GSENHA_API]/update/password

Response in case of success:

	{"status":"success","message":"Password successfully updated"}