# HostsFile

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **HostName** | Key | string | Specifies the name of the computer that will be mapped to an IP address. ||
| **IPAddress** | Write | string | Specifies the IP Address that should be mapped to the host name. ||
| **Ensure** | Write | string | Specifies if the hosts file entry should be created or deleted. |Present, Absent|

## Description

This resource is used to control entries on a the host file for a node.

## Examples

### Example 1

Add a new host to the host file

````powershell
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
        HostsFile HostEntry
        {
            HostName  = 'Host01'
            IPAddress = '192.168.0.1'
            Ensure    = 'Present'
        }
    }
}
````

### Example 2

Remove a host from the hosts file

````powershell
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
        HostsFile HostEntry
        {
            HostName  = 'Host01'
            IPAddress = '192.168.0.1'
            Ensure    = 'Absent'
        }
    }
}
````

