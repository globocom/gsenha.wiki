### Get your directory tree (GET /get/tree)

Get all your folders in a tree architecture.

Method: "/get/tree"

Usage example:

	$curl -v -H 'Authorization: Bearer XXXXXXXX' [GSENHA_API]/get/tree

Response in case of success:

	HTTP 200 and a JSON:

	{
	  "Folders": [
	    {
	      "Personal Folders": [
	        {
	          "name": "/Personal/User",        
	          "children": [
	            {
	              "name": "/Personal/User/External",
	              "name": "/Personal/User/Teste"
	            }
	          ]
	        }
	      ]
	    }, 
	    {
	      "Group Folders": [ 
	          {
				"name": "/Shared/group1",
	            "children": [
	              {
	                "name": "/Shared/group1/External"
	              }
	            ]
	          }
	        ]
		}	