# xNetworkTeam

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Name** | Key | String | Specifies the name of the network team to create. ||
| **TeamMembers** | Required | String[] | Specifies the network interfaces that should be a part of the network team. This is a comma-separated list. ||
| **TeamingMode** | Write | String | Specifies the teaming mode configuration. |SwitchIndependent, LACP, Static|
| **LoadBalancingAlgorithm** | Write | String | Specifies the load balancing algorithm for the network team. |Dynamic, HyperVPort, IPAddresses, MacAddresses, TransportPorts|
| **Ensure** | Write | String | Specifies if the network team should be created or deleted. |Present, Absent|

## Description

This resource is used to setup network teams on a node.

## Examples

### Example 1

Creates the Host Team with the NIC1 and NIC2 Interfaces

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
        xNetworkTeam HostTeam
        {
            Name = 'HostTeam'
            TeamingMode = 'SwitchIndependent'
            LoadBalancingAlgorithm = 'HyperVPort'
            TeamMembers = 'NIC1','NIC2'
            Ensure = 'Present'
        }
    }
}
````

### Example 2

Removes the NIC Team for the listed interfacess.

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
        xNetworkTeam HostTeam
        {
            Name = 'HostTeam'
            Ensure = 'Absent'
            TeamMembers = 'NIC1','NIC2','NIC3'
        }
    }
}
````

