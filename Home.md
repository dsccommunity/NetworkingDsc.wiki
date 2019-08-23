# Welcome to the NetworkingDsc wiki

Here you will find all the information you need to make use of the NetworkingDsc
DSC resources, including details of the resources that are available, current
capabilities and known issues, and information to help plan a DSC based
implementation of NetworkingDsc.

Please leave comments, feature requests, and bug reports in then
[issues section](../issues) for this module.

## Getting started

To get started download NetworkingDsc from the [PowerShell Gallery](http://www.powershellgallery.com/packages/NetworkingDsc/)
and then unzip it to one of your PowerShell modules folders
(such as $env:ProgramFiles\WindowsPowerShell\Modules).

To install from the PowerShell gallery using PowerShellGet (in PowerShell 5.0)
run the following command:

```powershell
Find-Module -Name NetworkingDsc -Repository PSGallery | Install-Module
```

To confirm installation, run the below command and ensure you see the NetworkingDsc
DSC resources available:

```powershell
Get-DscResource -Module NetworkingDsc
```

## Included resources

- [DefaultGatewayAddress](DefaultGatewayAddress)
- [DhcpClient](DhcpClient)
- [DnsClientGlobalSetting](DnsClientGlobalSetting)
- [DnsConnectionSuffix](DnsConnectionSuffix)
- [DNSServerAddress](DNSServerAddress)
- [Firewall](Firewall)
- [FirewallProfile](FirewallProfile)
- [HostsFile](HostsFile)
- [IPAddress](IPAddress)
- [IPAddressOption](IPAddressOption)
- [NetAdapterAdvancedProperty](NetAdapterAdvancedProperty)
- [NetAdapterBinding](NetAdapterBinding)
- [NetAdapterLso](NetAdapterLso)
- [NetAdapterName](NetAdapterName)
- [NetAdapterRDMA](NetAdapterRDMA)
- [NetAdapterRsc](NetAdapterRsc)
- [NetAdapterRss](NetAdapterRss)
- [NetAdapterState](NetAdapterState)
- [NetBIOS](NetBIOS)
- [NetConnectionProfile](NetConnectionProfile)
- [NetIPInterface](NetIPInterface)
- [NetworkTeam](NetworkTeam)
- [NetworkTeamInterface](NetworkTeamInterface)
- [ProxySettings](ProxySettings)
- [Route](Route)
- [WeakHostSend](WeakHostSend)
- [WeakHostReceive](WeakHostReceive)
- [WinsServerAddress](WinsServerAddress)
- [WinsSetting](WinsSetting)
