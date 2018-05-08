# NetAdapterRdma

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Name** | Key | String | Specifies the name of network adapter for which RDMA needs to be configured. ||
| **Enabled** | Write | Boolean | Specifies if the RDMA configuration should be enabled or disabled. Defaults to $true. ||

## Description

This resource is used to enable or disable RDMA on a network adapter.

## Examples

### Example 1

This configuration disables RDMA setting on the network adapter.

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
        NetAdapterRdma SMBAdapter1
        {
            Name = 'SMB1_1'
            Enabled = $false
        }
    }
}
````

### Example 2

This configuration enables RDMA setting on the network adapter.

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
        NetAdapterRdma SMBAdapter1
        {
            Name = 'SMB1_1'
            Enabled = $true
        }
    }
}
````

