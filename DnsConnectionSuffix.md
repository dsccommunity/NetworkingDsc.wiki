# DnsConnectionSuffix

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **InterfaceAlias** | Key | String | Alias of the network interface for which the DNS server address is set. ||
| **ConnectionSpecificSuffix** | Required | String | DNS connection-specific suffix to assign to the network interface. ||
| **RegisterThisConnectionsAddress** | Write | Boolean | Specifies that the IP address for this connection is to be registered. ||
| **UseSuffixWhenRegistering** | Write | Boolean | Specifies that this host name and the connection specific suffix for this connection are to be registered. ||
| **Ensure** | Write | String | Ensure that the network interface connection-specific suffix is present or not. |Present,  Absent|

## Description

This resource is used to control interface-specific DNS client configurations on a node.

## Examples

### Example 1

This configuration will set a DNS connection-specific suffix on a network interface that is identified by its alias.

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
        DnsConnectionSuffix DnsConnectionSuffix
        {
            InterfaceAlias           = 'Ethernet'
            ConnectionSpecificSuffix = 'contoso.com'
        }
    }
}
````

