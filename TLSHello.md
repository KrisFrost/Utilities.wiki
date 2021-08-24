TLSHello was written primarily to test connectivity to CRL Distribution Pints as well as AIA Urls.  

Update:  8/24/21 - TLSHello was created using .Net framework.

In the config file now, System.Diagnostics is enabled so that a log file can be generated for the entire sockets conversation for troubleshooting purposes.

This utility goes out and initially checks the validity of a certificate and reports any issues.  There are many utilities out there for this functionality.

However, some of the toughest issues to resolve are when networking traffic is properly configured for communication to the initial server doing the TLS authentication with.  Conversely, the returned certificate contains CRL DP's or AIA and the traffic to those URL's is blocked.  Even worse, sometimes the URL contains in either of these resolve to multiple IP addresses and traffic works to some of the IP's but is blocked to others.

The goal of TLSHello is to check ChainElements for OID values for AIA & CRLDP's.  If present, gather any URL's in the data, then do a lookup and try to get all the IP addresses returned for the host name.  Then perform a simple TCP ping test and potentially test http connectivity.

The goal is to save a lot of time and frustration trying to gather and go through network sniffs to troubleshoot these problems.

Note, this utility will need to be ran on the server having issues or in a vnet/subnet configured with the same, routes, NSG's etc.

Help:
TLSHello makes a https connection and gives server info about that connection.

Options: -i for remote conn. Syntax: tlshello.exe -i microsoft.com:443

To test bad certificates, try this website out.
https://badssl.com/

It provides several different certificate error scenarios.



