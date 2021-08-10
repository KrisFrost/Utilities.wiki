This page is setup for the Sox2 utility.
exe download for this file.
https://github.com/KrisFrost/Utilities/blob/4ef0c847b29741da0a1ea7e070be66c8f975afc5/Sox2.zip

Sox2 is a follow up to Sox which was originally designed to perform a TCP ping back in 2001.  Sox2 is an evolution in that it allows you to run a tcp ping continuous.  

This can be used to test TCP connections to a URL/IP address and on a Windows computer, can send any errors to the Application event log.
The event will be logged with EventId 65535.

This will allow any monitoring tools to notify you of any issue.  

Note - Sox 2 will only test a connection for 5 seconds.

If you have an Azure APIM service and are having connection issues to it, you can also use the -apim option to test connectivity to ports 80, 443, 3443.  You also need to check the network connectivity blade for apim as well.
 
Test Azure Apim ports: -<Command> <FQDN or IPAddress>
Syntax: sox2 -apim yourapim.azure-api.net

-apim This will test ports needed for APIM to work 80, 443, 3443.
https://docs.microsoft.com/en-us/azure/api-management/api-management-using-with-vnet#-common-network-configuration-issues


--- Test IP/FQDN & port with logging

Syntax: sox2 192.168.0.1 80 -y or sox server.acme.com 80 -n

First parameter:        Specify IP address or host name to connect to.

Second parameter:       Port to connect to.  I.e. 80 for http.

Third parameter:        Enable event logging. -Y or -N
                        If enabled an warning message will be logged to the
                        Application Log.  Event ID 65535



--- Continuous Test IP/FQDN & port

Syntax: sox2 192.168.0.1 80 -y -c or sox server.acme.com 80 -n -c

First parameter:        Specify IP address or host name to connect to.

Second parameter:       Port to connect to.  I.e. 80 for http.

Third parameter:        Enable event logging. -Y or -N
                        If enabled an warning message will be logged to the
                        Application Log.  Event ID 65535

Fourth Parameter:       Continuous Ping -c