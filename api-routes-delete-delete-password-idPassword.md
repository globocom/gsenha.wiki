### Delete a password (DELETE /delete/password/<int:idPassword>)

Delete a password, in case of shared passwords it will be deleted for all members. 

Usage example:

	$curl -vvv -H 'Authorization: Bearer XXXXXXXX' -X "DELETE" [GSENHA_API]/delete/password/123

Response in case of success:

	{"status":"success","message":"Password successfully deleted"}