# xDefaultGatewayAddress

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

Removing the default gateway from an interface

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
        xDefaultGatewayAddress RemoveDefaultGateway
        {
            InterfaceAlias = 'Ethernet'
            AddressFamily  = 'IPv4'
        }
    }
}
````

### Example 2

Adding a default gateway to the interface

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
        xDefaultGatewayAddress SetDefaultGateway
        {
            Address        = '192.168.1.1'
            InterfaceAlias = 'Ethernet'
            AddressFamily  = 'IPv6'
        }
    }
}
````

