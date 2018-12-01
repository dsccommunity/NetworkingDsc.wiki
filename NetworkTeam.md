# NetworkTeam

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Name** | Key | String | Specifies the name of the network team to create. ||
| **TeamMembers** | Required | String[] | Specifies the network interfaces that should be a part of the network team. This is a comma-separated list. ||
| **TeamingMode** | Write | String | Specifies the teaming mode configuration. |SwitchIndependent, LACP, Static|
| **LoadBalancingAlgorithm** | Write | String | Specifies the load balancing algorithm for the network team. |Dynamic, HyperVPort, IPAddresses, MacAddresses, TransportPorts|
| **Ensure** | Write | String | Specifies if the network team should be created or deleted. Defaults to 'Present'. |Present, Absent|

## Description

This resource is used to setup network teams on a node.

## Examples

### Example 1

Creates the switch independent Network Team 'HostTeam' using the NIC1
and NIC2 interfaces. It sets the load balacing algorithm to 'HyperVPort'.
The config will then wait for the 'HostTeam' to achieve the 'Up' status.

```powershell
Configuration Example
{
    param
    (
        [Parameter()]
        [System.String[]]
        $NodeName = 'localhost'
    )

    Import-DSCResource -ModuleName NetworkingDsc

    Node $NodeName
    {
        NetworkTeam HostTeam
        {
            Name                   = 'HostTeam'
            TeamingMode            = 'SwitchIndependent'
            LoadBalancingAlgorithm = 'HyperVPort'
            TeamMembers            = 'NIC1', 'NIC2'
            Ensure                 = 'Present'
        }

        WaitForNetworkTeam WaitForHostTeam
        {
            Name      = 'HostTeam'
            DependsOn = '[NetworkTeam]HostTeam'
        }
    }
}
```

### Example 2

Removes the NIC Team 'HostTeam' from the interfaces NIC1, NIC2 and NIC3.

```powershell
Configuration Example
{
    param
    (
        [Parameter()]
        [System.String[]]
        $NodeName = 'localhost'
    )

    Import-DSCResource -ModuleName NetworkingDsc

    Node $NodeName
    {
        NetworkTeam HostTeam
        {
            Name        = 'HostTeam'
            Ensure      = 'Absent'
            TeamMembers = 'NIC1', 'NIC2', 'NIC3'
        }
    }
}
```

