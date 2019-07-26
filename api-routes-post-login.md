### Login (POST /login)

Login must be done to retrieve the authentication token. This token must be sent in every request after login. 

Method: "/login"

Required JSON:

	{"username":"user","password":"password"}

Usage example:

	$curl -v -H "Content-Type: application/json" -d '{"username":"username123","password":"passwd123"}' [GSENHA_API]/login

Response in case of success:

	HTTP 200 and a JSON:

	{"token":"authentication-token"}