**Parameters**

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **InterfaceAlias** | Key | string | The desired state of the DHCP Client. | |
| **AddressFamily** | Key | string | Alias of the network interface for which the DNS server address is set. | IPv4,  IPv6|
| **State** | Required | string | IP address family. | Enabled,  Disabled|

# Description

The resource is responsible for creating and managing DHCP Clients for a network
interface on a node.

**Examples**


***Example 1***

Enabling DHCP Client for the Ethernet Alias

````powershell

configuration Example
{
    param
    (
        [string[] ]$NodeName = 'localhost'
    )

    Import-DscResource -Module xNetworking

    Node $NodeName
    {
        xDhcpClient EnableDhcpClient
        {
            State          = 'Enabled'
            InterfaceAlias = 'Ethernet'
            AddressFamily  = 'IPv4'
        }
    }
}
````

