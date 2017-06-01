## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **IPAddress** | Key | string | The desired IP address. ||
| **InterfaceAlias** | Key | string | Alias of the network interface for which the IP address should be set. ||
| **PrefixLength** | Write | uint32 | The prefix length of the IP Address. ||
| **AddressFamily** | Write | string | IP address family. |IPv4,  IPv6|

## Description

This resource is used to control a node's IP address. This can be used in
conjunction with disabling DHCP to set static IP addresses.

## Examples

### Example 1

Disabling DHCP and adding a static IP Address for IPv6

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
        xDhcpClient DisabledDhcpClient
        {
            State          = 'Disabled'
            InterfaceAlias = 'Ethernet'
            AddressFamily  = 'IPv6'
        }

        xIPAddress NewIPAddress
        {
            IPAddress      = '2001:4898:200:7:6c71:a102:ebd8:f482'
            InterfaceAlias = 'Ethernet'
            PrefixLength   = 24
            AddressFamily  = 'IPV6'
        }
    }
}
````

