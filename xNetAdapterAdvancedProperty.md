# xNetAdapterAdvancedProperty

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **RegistryKeyword** | Key | String | Specifies the registrykeyword of the property that should be in desired state. |*FlowControl, *InterruptModeration, *IPChecksumOffloadIPv4, *JumboPacket, *LsoV2IPv4, *LsoV2IPv6, *MaxRssProcessors, *NumaNodeId, *NumRssQueues, *PriorityVLANTag, *ReceiveBuffers, *RSS, *RssBaseProcNumber, *RssMaxProcNumber, *RSSProfile, *SpeedDuplex, *TCPChecksumOffloadIPv4, *TCPChecksumOffloadIPv6, *TransmitBuffers, *UDPChecksumOffloadIPv4, *UDPChecksumOffloadIPv6, AdaptiveIFS, ITR, LogLinkStateEvent, MasterSlave, NetworkAddress, WaitAutoNegComplete|
| **NetworkAdapterName** | Required | String | Specifies the network adapter name. ||
| **RegistryValue** | Required | String | Specifies the registryvalue. ||
| **DisplayValue** | Read | String | Output Display value of selected RegistryKeyword. ||

## Description

This resource is used to change advanced properties on a network adapter.
Please check the supported registry values before creating a configuration.


## Examples

### Example 1

This configuration changes the JumboPacket Size.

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
        xNetAdapterAdvancedProperty JumboPacket9014
        {
            NetworkAdapterName  = 'Ethernet'
            RegistryKeyword     = "*JumboPacket"
            RegistryValue       = 9014
        }
    }
}
````

