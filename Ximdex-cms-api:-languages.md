Ximdex CMS provides multiple languages that you can enable on the Control Panel. Also, you can query the Ximdex API too for this information:

| Description   | Log in into Ximdex CMS |
| :------------- |:-------------|
| **URL**      | /api/lang |
|   **Parameters**   |  **ximtoken** (required): session token obtained with the login action.
| | **langid** (optional): if present, the info of this specific language will be returned. |
| **Response** | Array of channels containing the following information about each one: **IdChannel**, the channel id, **Name**, the name of the channel and **Description**, the channel description.   |
|**Example**|    |
|_POST Request #1_|`curl -X POST --data "ximtoken=XXABCDEFGHXX" http://example.org/ximdex/api/lang`|
|_GET Request #1_|`curl -X GET "http://example.org/ximdex/api/lang?ximtoken=XXABCDEFGHXX"`|
|_Response #1_|`{"error":0,"data":[{"IdLanguage":"10002","Name":"Spanish","IsoName":"es"},{"IdLanguage":"10003","Name":"English","IsoName":"en"}]}`|
|_POST Request #2_|`curl -X POST --data "langid=10002&ximtoken=XXABCDEFGHXX" http://example.org/ximdex/api/lang`|
|_GET Request #2_|`curl -X GET "http://example.org/ximdex/api/lang?langid=10002&ximtoken=XXABCDEFGHXX"`|
|_Response #2_|`{"error":0,"data":[{"IdLanguage":"10002","Name":"Spanish","IsoName":"es"}]}`|