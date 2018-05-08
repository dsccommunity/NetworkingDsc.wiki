# NetAdapterAdvancedProperty

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **RegistryKeyword** | Key  | String | Specifies the registrykeyword of the property that should be in desired state. |*DcbxMode, *EncapsulatedPacketTaskOffload, *FlowControl, *InterruptModeration, *IPChecksumOffloadIPv4, *JumboPacket, *LsoV2IPv4, *LsoV2IPv6, *MaxRssProcessors, *NetworkDirect, *NumaNodeId, *NumRssQueues, *PacketDirect, *PriorityVLANTag, *QOS, *ReceiveBuffers, *RecvCompletionMethod, *RoceMaxFrameSize, *RscIPv4, *RSS, *RssBaseProcNumber, *RssMaxProcNumber, *RssOnHostVPorts, *RSSProfile, RxIntModeration, RxIntModerationProfile, *SpeedDuplex, *Sriov, *TCPChecksumOffloadIPv4, *TCPChecksumOffloadIPv6, *TCPUDPChecksumOffloadIPv4, *TCPUDPChecksumOffloadIPv6, *TransmitBuffers, TxIntModerationProfile, *UDPChecksumOffloadIPv4, *UDPChecksumOffloadIPv6, VlanID, *VMQ, *VMQVlanFiltering, AdaptiveIFS, ITR, LogLinkStateEvent, MasterSlave, NetworkAddress, WaitAutoNegComplete|
| **NetworkAdapterName** | Key | String | Specifies the network adapter name. ||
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

    Import-DSCResource -ModuleName NetworkingDsc

    Node $NodeName
    {
        NetAdapterAdvancedProperty JumboPacket9014
        {
            NetworkAdapterName  = 'Ethernet'
            RegistryKeyword     = "*JumboPacket"
            RegistryValue       = 9014
        }
    }
}
````

