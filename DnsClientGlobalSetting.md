# DnsClientGlobalSetting

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **IsSingleInstance** | Key | String | Specifies the resource is a single instance, the value must be 'Yes'. |Yes|
| **SuffixSearchList** | Write | String[] | Specifies a list of global suffixes that can be used in the specified order by the DNS client for resolving the IP address of the computer name. ||
| **UseDevolution** | Write | Boolean | Specifies that devolution is activated. ||
| **DevolutionLevel** | Write | Uint32 | Specifies the number of labels up to which devolution should occur. ||

## Description

This resource is used to control global DNS client settings for a node.

## Examples

### Example 1

Configure only contoso.com for the DNS Suffix

```powershell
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
        DnsClientGlobalSetting AddDNSSuffix
        {
            IsSingleInstance = 'Yes'
            SuffixSearchList = 'contoso.com'
            UseDevolution    = $true
            DevolutionLevel  = 0
        }
    }
}
```

### Example 2

Configure fabrikam.com and fourthcoffee.com for the DNS SuffixSearchList

```powershell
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
        DnsClientGlobalSetting AddMultipleDNSSuffix
        {
            IsSingleInstance = 'Yes'
            SuffixSearchList = ('fabrikam.com', 'fourthcoffee.com')
            UseDevolution    = $true
            DevolutionLevel  = 0
        }
    }
}
```

