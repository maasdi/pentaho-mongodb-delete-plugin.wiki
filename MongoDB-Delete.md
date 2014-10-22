The **MongoDB Delete** transformation step enables you to delete documents inside MongoDB collection. For additional information about MongoDB, see the MongoDB documentation.

###### Configure connection

The Configure connection tab enables you to specify the database and collection to query.

| Option | Definition |
| ------ | :--------- |
| Step name | Name of the step as it appears in the transformation workspace.|
| Host name(s) or IP address(es) | The network name or address of MongoDB innstance |
| Use all replica set members/mongos | Differentiates between a replica set containing one node and a stand-alone single Mongo host.|
| Port | Indicates the port number of the MongoDB instance or instances. Specify a default port to use if no port numbers are specified in the Host name(s) or IP address(es) field |
| Username | Indicates the username required to access the database. |
| Password | Indicates the password associated with the provided Username. |
| Authenticate using Kerberos | Indicates whether to use the Kerberos service to manage the authentication process. If you check this, make sure that you enter the Kerberos principal as the Username.|
| Connection timeout | Designates how long to wait for a connection to a database (in milliseconds) before terminating the connection attempt. Leave blank to never terminate the connection. |
| Socket timeout | Designates how long to wait for a write operation (in milliseconds) before terminating the operation. Leave blank to never terminate the operation. |

###### Delete options
The Delete Options tab enables you to specify which database and collection you want to retrieve information from. You can also indicate the read preferences and tag sets in this tab