This utility was created to test status of an http service.  In some cases when a web server may still process a TCP connection, it still may not be able to process HTTP connections.

This utility was built originally to test Azure APIM services.

The URL's with the following suffixes can be used to test APIM services being active.

Get the Url's from the Apim Overview page.

Gateway Service
https://<GatewayUrl>/status-0123456789abcdef

Developer portal
https://<DeveloperUrl/internal-status-0123456789abcdef

Management
https://<ManagementUrl/servicestatus