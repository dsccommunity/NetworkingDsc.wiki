# xNetAdapterRsc

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Name** | Key | String | Specifies the Name of network adapter. ||
| **Protocol** | Required | String | Specifies which protocol to make changes to. |IPv4, IPv6, All|
| **State** | Required | Boolean | Specifies whether RSC should be enabled or disabled. ||
| **StateIPv4** | Read | String | Returns the current state of RSC for IPv4 ||
| **StateIPv6** | Read | String | Returns the current state of RSC for IPv6 ||

## Description

This resource is used to enable or disable RSC (Recv Segment Coalescing) for specific protocols on a network adapter.

## Examples

### Example 1

This configuration disables RSC for IPv6 on the network adapter.

````powershell
Configuration Example
{
    param
    (
        [Parameter()]
        [System.String[]] 
        $NodeName = 'localhost'
    )

    Import-DSCResource -ModuleName xNetworking

    Node $NodeName
    {
        xNetAdapterRsc DisableRscIPv6
        {
            Name = 'Ethernet'
            Protocol = 'IPv6'
            State = $false
        }
    }
}
````

### Example 2

This configuration disables RSC for IPv4 on the network adapter.

````powershell
Configuration Example
{
    param
    (
        [Parameter()]
        [System.String[]] 
        $NodeName = 'localhost'
    )

    Import-DSCResource -ModuleName xNetworking

    Node $NodeName
    {
        xNetAdapterRsc DisableRscIPv4
        {
            Name = 'Ethernet'
            Protocol = 'IPv4'
            State = $false
        }
    }
}
````

### Example 3

This configuration disables RSC on the network adapter.

````powershell
Configuration Example
{
    param
    (
        [Parameter()]
        [System.String[]] 
        $NodeName = 'localhost'
    )

    Import-DSCResource -ModuleName xNetworking

    Node $NodeName
    {
        xNetAdapterRsc DisableRscIPv4
        {
            Name = 'Ethernet'
            Protocol = 'All'
            State = $false
        }
    }
}
````

