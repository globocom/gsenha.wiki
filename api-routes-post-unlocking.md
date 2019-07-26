### Unlock shared passwords to a new user - part 2 (POST /unlocking)

Method: "/unlocking"

Required JSON:

	{"group":"grup","usertounlock":"user2","passwords":[],"token":"token"}

The token must be the same received on the previously request, and the passwords field must be the passwords encrypted with the server public key.

Usage example:

	$curl -v -H 'Authorization: Bearer XXXXXXXX' -H "Content-Type: application/json" -d '{"token":"token from part 1","usertounlock":"user2","passwords":[{},{},{}]}' [GSENHA_API]/unlock

Response in case of success:

	{"status":"success","message":"Passwords successfully unlocked"}