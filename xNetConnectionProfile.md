# xNetConnectionProfile

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **InterfaceAlias** | Key | string | Specifies the alias for the Interface that is being changed. ||
| **IPv4Connectivity** | Write | string | Sets the NetworkCategory for the interface. |Disconnected,  NoTraffic,  Subnet,  LocalNetwork,  Internet|
| **IPv6Connectivity** | Write | string | Specifies the IPv4 Connection Value. |Disconnected,  NoTraffic,  Subnet,  LocalNetwork,  Internet|
| **NetworkCategory** | Write | string | Specifies the IPv6 Connection Value. |Public,  Private|

## Description

This resource is used to set a node's connection profile.

## Examples

### Example 1

Sets the Ethernet adapter to Public and IPv4/6 to Internet Connectivity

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
        xNetConnectionProfile Example
        {
            InterfaceAlias   = 'Ethernet'
            NetworkCategory  = 'Public'
            IPv4Connectivity = 'Internet'
            IPv6Connectivity = 'Internet'
        }
    }
}
````

