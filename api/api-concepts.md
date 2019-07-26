API concepts
---

### Response results

All methods have a HTTP status code (200,400,403,500) and a JSON with some information.

	In case of success:

	{"status":"success","message":"message"}

	In case of error:

	{"status":"error","message":"error message"}