# DefaultGatewayAddress

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **InterfaceAlias** | Key | string | Alias of the network interface for which the default gateway address is set. ||
| **AddressFamily** | Key | string | IP address family. |IPv4,  IPv6|
| **Address** | Write | string | The desired default gateway address - if not provided default gateway will be removed. ||

## Description

The resource is responsible for creating and managing the Default Gateway for
an interface on a node.

## Examples

### Example 1

Remove the IPv4 default gateway from the network interface
'Ethernet'.

````powershell
Configuration Example
{
    param
    (
        [Parameter()]
        [System.String[]]
        $NodeName = 'localhost'
    )

    Import-DscResource -Module NetworkingDsc

    Node $NodeName
    {
        DefaultGatewayAddress RemoveDefaultGateway
        {
            InterfaceAlias = 'Ethernet'
            AddressFamily  = 'IPv4'
        }
    }
}
````

### Example 2

Set the IPv4 default gateway of the network interface 'Ethernet'
to '192.168.1.1'.


````powershell
Configuration Example
{
    param
    (
        [Parameter()]
        [System.String[]]
        $NodeName = 'localhost'
    )

    Import-DscResource -Module NetworkingDsc

    Node $NodeName
    {
        DefaultGatewayAddress SetDefaultGateway
        {
            Address        = '192.168.1.1'
            InterfaceAlias = 'Ethernet'
            AddressFamily  = 'IPv4'
        }
    }
}
````

