This action allows to retrieve information about the **channels** configured in Ximdex or to obtain the allowed channel for a specific node. 
Channels in Ximdex CMS represent the different output formats of your documents. The more common channels defined used to be html (for web browsers), rss (in plain xml format), print (for a printer preview), …

| Description   | Get all the channels of Ximdex CMS |
| :------------- |:-------------|
| **URL**      | /api/channel |
|   **Parameters**   |  **ximtoken** (required): session token obtained with the login action.
| | **channelid** (optional): if present, the info of this specific channel will be returned. |
| **Response** | Array of channels containing the following information about each one: **IdChannel**, the channel id, **Name**, the name of the channel and **Description**, the channel description.   |
|**Example**|    |
|_POST Request #1_|`curl -X POST --data "ximtoken=XXABCDEFGHXX" http://example.org/ximdex/api/lang`|
|_GET Request #1_|`curl -X GET "http://example.org/ximdex/api/lang?ximtoken=XXABCDEFGHXX"`|
|_Response #1_|`{"error":0,"data":[{"IdLanguage":"10002","Name":"Spanish","IsoName":"es"},{"IdLanguage":"10003","Name":"English","IsoName":"en"}]}`|
|_POST Request #2_|`curl -X POST --data "langid=10002&ximtoken=XXABCDEFGHXX" http://example.org/ximdex/api/lang`|