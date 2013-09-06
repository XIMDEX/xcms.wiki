This is simplest action you can perform into a node: retrieve information about it.

| Description   | Get the information about a specific node |
| :------------- |:-------------|
| **URL**      | /api/node |
|   **Parameters**   |  **ximtoken** (required): session token obtained with the login action.
|| nodeid (required): the node ID we want to get the info.
| **Response** | Array of nodetypes containing the following information about each one: **idnodetype**, the nodetype ID; **name**, the name of the nodetype; **description**, the description of the nodetype; **mimetype**, the mimetype of the nodetype.   |
|**Example**|    |
|_POST Request #1_|`curl -X POST --data "ximtoken=XXABCDEFGHXX" http://example.org/ximdex/api/nodetype`|
|_GET Request #1_|`curl -X GET "http://example.org/ximdex/api/nodetype?ximtoken=XXABCDEFGHXX"`|
|_Response #1_|`{"error":0,"data":[{"idnodetype":"5001","name":"Root","description":"Root node of Ximdex","mimetype":"httpd\/unix-directory"},{"idnodetype":"5002","name":"ControlCenter","description":"Ximdex control center","mimetype":"httpd\/unix-directory"}, … ]}`|