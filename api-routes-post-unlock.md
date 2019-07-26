### Unlock shared passwords to a new user - part 1 (POST /unlock)

Unlock a new user to see the previously added shared passwords. It is necessary that a user who already have access to the passwords perform this action. It is made in two parts.

Method: "/unlock"

Required JSON:

	{"group":"grupName","usertounlock":"user to be unlocked"}

* **group**: group of the new user. The user performing this action must be a member of the same group. 
* **usertounlock**: the user that will be unlocked

All fields are required.

Usage example:

	$curl -v -H 'Authorization: Bearer XXXXXXXX' -H "Content-Type: application/json" -d '{"group":"groupName","usertounlock":"user2"}' [GSENHA_API]/unlock

Response in case of success:

	{"status":"success","passwords":[{"idGrupo":"123","idPastas":"1234","idCompartilhado":"111","passwd":"encrypted passwd base64 encoded","name":"passwd123","login":"encrypted login base64 encoded","url":"encrypted url base64 encoded","description":"encrypted description base64 encoded"},{"idGrupo":"123","idPastas":"1234","idCompartilhado":"111","passwd":"encrypted passwd base64 encoded","name":"passwd123","login":"encrypted login base64 encoded","url":"encrypted url base64 encoded","description":"encrypted description base64 encoded"}],"pubkey":"-----BEGIN PUBLIC KEY----- ... -----END PUBLIC KEY-----","token":"token"}

All passwords are retrieved encrypted, and the user who is performing the request should decrypt them, and encrypt again with the public key received. All metadata must not be modified. An integrity teste will be made on server side, if it fails the request will not work. 

After the decryption and re-encryption, the user who made the first request will have to make another one, listed below, to finally unlock the user. 