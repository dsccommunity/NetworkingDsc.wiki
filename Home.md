# Welcome to the xNetworking wiki

Here you will find all the information you need to make use of the xNetworking
DSC resources, including details of the resources that are available, current
capabilities and known issues, and information to help plan a DSC based
implementation of xNetworking.

Please leave comments, feature requests, and bug reports in then
[issues section](../issues) for this module.

## Getting started

To get started download xNetworking from the [PowerShell Gallery](http://www.powershellgallery.com/packages/xNetworking/)
and then unzip it to one of your PowerShell modules folders
(such as $env:ProgramFiles\WindowsPowerShell\Modules).

To install from the PowerShell gallery using PowerShellGet (in PowerShell 5.0)
run the following command:

```powershell
Find-Module -Name xNetworking -Repository PSGallery | Install-Module
```

To confirm installation, run the below command and ensure you see the xNetworking
DSC resources available:

```powershell
Get-DscResource -Module xNetworking
```

## Included resources

- [xDefaultGatewayAddress](xDefaultGatewayAddress)
- [xDhcpClient](xDhcpClient)
- [xDnsClientGlobalSetting](xDnsClientGlobalSetting)
- [xDnsConnectionSuffix](xDnsConnectionSuffix)
- [xDNSServerAddress](xDNSServerAddress)
- [xFirewall](xFirewall)
- [xFirewallProfile](xFirewallProfile)
- [xHostsFile](xHostsFile)
- [xIPAddress](xIPAddress)
- [xIPAddressOption](xIPAddressOption)
- [xNetAdapterAdvancedProperty](xNetAdapterAdvancedProperty)
- [xNetAdapterBinding](xNetAdapterBinding)
- [xNetAdapterLso](xNetAdapterLso)
- [xNetAdapterName](xNetAdapterName)
- [xNetAdapterRDMA](xNetAdapterRDMA)
- [xNetAdapterRsc](xNetAdapterRsc)
- [xNetAdapterRss](xNetAdapterRss)
- [xNetBIOS](xNetBIOS)
- [xNetConnectionProfile](xNetConnectionProfile)
- [xNetworkTeam](xNetworkTeam)
- [xNetworkTeamInterface](xNetworkTeamInterface)
- [xProxySettings](xProxySettings)
- [xRoute](xRoute)
- [xWeakHostSend](xWeakHostSend)
- [xWeakHostReceive](xWeakHostReceive)
- [xWINSSetting](xWINSSetting)
