

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **InterfaceAlias** | Key | string | Alias of the network interface for which the DHCP Client is set. ||
| **AddressFamily** | Key | string | IP address family. |IPv4,  IPv6|
| **State** | Required | string | The desired state of the DHCP Client. |Enabled,  Disabled|

## Description

The resource is responsible for creating and managing DHCP Clients for a network
interface on a node.

## Examples

### Example 1

Enabling DHCP Client for the Ethernet Alias

````powershell
Configuration Example
{
    param
    (
        [Parameter()]
        [System.String[]]
        $NodeName = 'localhost'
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

