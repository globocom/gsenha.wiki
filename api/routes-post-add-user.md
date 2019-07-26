### Add a user (POST /add/user)

The user should add herself/himself.

Method: "/add/user"

Required JSON:

	{"user":"username","password":"password","pubkey":"user's public key"}

Usage example:

	$ curl -vvv -H "Content-Type: application/json" -d '{"user":"leopoldo","password":"pantera123","pubkey":
	"-----BEGIN PUBLIC KEY-----
	MIICIjANBgkqhkiG9w0BAQEFAAOCAg8AMIICCgKCAgEAzZ8nVQ0nY+cOdwTO+alX
	/yKLeqB9SIO//Z454osmjcwqF2vP+lhhOsr+pWyL9MMcrnuGzkuVW0KDmL0ej378
	jEIoK3Vzv0NLDIUesw0yBghVJk3BWIw8AXKajBJUP3X0nv/pAQjTeMQX9SoEpka5
	vrEWi0dDQWJIDWDUSHAUDHWQUDGdjewdhewuqhdqdhuwqhduweTl8rasyMinY93I
	DHEUDsnjdeuqhdNDHeuwidgh2bdjeBDEUdbedbnejHEUdhna1o2kddm1dl1ndind
	gRFZRzb/smfUMW1n/Fi3RXfWEKumvKzSG/MSVjDaAa4AlAUiSnVySa0kZK+v3oAc
	EPxzOGzl32sqQEGLjoOZC78DlJjxhwJ7g+YI8XQ92sDYB2KFPo4Bt6D20TBgtzVQ
	RpTpBmKbVGXQPMukTc5Iov0CAwEAAQ==
	-----END PUBLIC KEY-----"}' [GSENHA_API]/add/user

Response in case of success:

	HTTP 200 and a JSON:

	{"status":"success","message":"user successfully added, now you can login"}