# ProxySettings

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **IsSingleInstance** | Key | String | Specifies the resource is a single instance, the value must be 'Yes'. |Yes|
| **Ensure** | Write | String | Specifies if computer proxy settings should be set. Defaults to 'Present'. |Present, Absent|
| **ConnectionType** | Write | String | Defines if the proxy settings should be configured for default connections, legacy connections or all connections. Defaults to 'All'. |All, Default, Legacy|
| **EnableAutoDetection** | Write | Boolean | Enable automatic detection of the proxy settings. Defaults to 'False'. ||
| **EnableAutoConfiguration** | Write | Boolean | Use automatic configuration script for specifying proxy settings. Defaults to 'False'. ||
| **EnableManualProxy** | Write | Boolean | Use manual proxy server settings. Defaults to 'False'. ||
| **AutoConfigURL** | Write | String | The URL of the automatic configuration script to specify the proxy settings. Should be specified if 'EnableAutoConfiguration' is 'True'. ||
| **ProxyServer** | Write | String | The address and port of the manual proxy server to use. Should be specified if 'EnableManualProxy' is 'True'. ||
| **ProxyServerExceptions** | Write | String[] | Bypass proxy server for addresses starting with addresses in this list. ||
| **ProxyServerBypassLocal** | Write | Boolean | Bypass proxy server for local addresses. Defaults to 'False'. ||

## Description

The resource is used to configure internet proxy settings for a computer.

## Examples

### Example 1

Sets the computer to automatically detect the proxy settings.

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
        ProxySettings AutoConfigurationProxy
        {
            IsSingleInstance        = 'Yes'
            Ensure                  = 'Present'
            EnableAutoDetection     = $true
            EnableAutoConfiguration = $false
            EnableManualProxy       = $false
        }
    }
}
````

### Example 2

Sets the computer to use an automatic WPAD configuration script that will
be downloaded from the URL 'http://wpad.contoso.com/wpad.dat'.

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
        ProxySettings AutoConfigurationProxy
        {
            IsSingleInstance        = 'Yes'
            Ensure                  = 'Present'
            EnableAutoDetection     = $false
            EnableAutoConfiguration = $true
            EnableManualProxy       = $false
            AutoConfigURL           = 'http://wpad.contoso.com/wpad.dat'
        }
    }
}
````

### Example 3

Sets the computer to use a manually configured proxy server
with the address 'proxy.contoso.com' on port 8888. Traffic to addresses
starting with 'web1' or 'web2' or any local addresses will not be sent
to the proxy.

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
        ProxySettings ManualProxy
        {
            IsSingleInstance        = 'Yes'
            Ensure                  = 'Present'
            EnableAutoDetection     = $false
            EnableAutoConfiguration = $false
            EnableManualProxy       = $true
            ProxyServer             = 'proxy.contoso.com:8888'
            ProxyServerExceptions   = 'web1', 'web2'
            ProxyServerBypassLocal  = $true
        }
    }
}
````

