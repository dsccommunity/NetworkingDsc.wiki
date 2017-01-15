**Parameters**

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **InterfaceAlias** | Key | string | Alias of the network interface for which the DNS server address is set. | |
| **AddressFamily** | Key | string | IP address family. | IPv4,  IPv6|
| **Address** | Required | string | The desired DNS Server address(es). | |
| **Validate** | Write | boolean | Requires that the DNS Server addresses be validated if they are updated. It will cause the resouce to throw a 'A general error occurred that is not covered by a more specific error code.' error if set to True and specified DNS Servers are not accessible. | |

# Description

This resource is used to control a node's DNS Server address(s).

**Examples**


***Example 1***

Configure DNS Server for the Ethernet adapter

````powershell
configuration Example
{
    param
    (
        [string[]] $NodeName = 'localhost'
    )

    Import-DscResource -Module xNetworking

    Node $NodeName
    {
        xDnsServerAddress DnsServerAddress
        {
            Address        = '127.0.0.1'
            InterfaceAlias = 'Ethernet'
            AddressFamily  = 'IPv4'
            Validate       = $true
        }
    }
}
````

