# Azure VM Disk Management with Encryption

This script dynamically applies encryption settings to both OS disks and data disks of an Azure Virtual Machine (VM). It supports both **platform-managed keys** and **customer-managed keys (CMK)** and automates the creation and attachment of multiple data disks.

## Features

- **Encryption Options**:
  - Platform-managed keys (default).
  - Customer-managed keys stored in Azure Key Vault.
- **Dynamic Data Disk Management**:
  - Add multiple data disks with customizable configurations.
  - Automatically attach disks to specified Logical Unit Numbers (LUNs).
- **Uniform Encryption**:
  - Applies the same encryption configuration to OS disk and all data disks.

## Prerequisites

1. **Azure PowerShell Module**:
   - Ensure the Azure PowerShell module is installed. Use:
     ```bash
     Install-Module -Name Az -AllowClobber -Scope CurrentUser
     ```
2. **Azure Account**:
   - Log in to your Azure account:
     ```bash
     Connect-AzAccount
     ```
3. **Key Vault Permissions (if using CMK)**:
   - Ensure the Key Vault has the necessary permissions for the script to access the encryption keys.

## Variables

Modify the following variables in the script as per your setup:

| Variable              | Description                                                                                   |
|-----------------------|-----------------------------------------------------------------------------------------------|
| `ResourceGroupName`   | The name of the resource group containing your VM.                                            |
| `VMName`              | The name of the target virtual machine.                                                      |
| `Location`            | The Azure region (e.g., `EastUS`).                                                           |
| `UseCustomerManagedKey` | Set to `true` to use customer-managed keys or `false` to use platform-managed keys.         |
| `KeyVaultId`          | The Azure Resource ID of the Key Vault (required if using CMK).                               |
| `KeyUrl`              | The URL to the specific encryption key in Key Vault (required if using CMK).                 |
| `DiskConfigs`         | An array of data disk configurations including disk name, size, storage type, and LUN number. |

## Script Overview

1. **OS Disk Encryption**:
   - Applies the specified encryption configuration to the OS disk of the VM.

2. **Data Disk Management**:
   - Creates and attaches data disks to the VM dynamically based on the `DiskConfigs` array.

3. **Error Handling**:
   - Provides detailed error messages for failed disk operations.

## How to Use

1. Clone or copy the script into a `.ps1` file:
   ```bash
   # Azure VM Disk Management with Encryption

This script dynamically applies encryption settings to both OS disks and data disks of an Azure Virtual Machine (VM). It supports both **platform-managed keys** and **customer-managed keys (CMK)** and automates the creation and attachment of multiple data disks.

## Features

- **Encryption Options**:
  - Platform-managed keys (default).
  - Customer-managed keys stored in Azure Key Vault.
- **Dynamic Data Disk Management**:
  - Add multiple data disks with customizable configurations.
  - Automatically attach disks to specified Logical Unit Numbers (LUNs).
- **Uniform Encryption**:
  - Applies the same encryption configuration to OS disk and all data disks.

## Prerequisites

1. **Azure PowerShell Module**:
   - Ensure the Azure PowerShell module is installed. Use:
     ```bash
     Install-Module -Name Az -AllowClobber -Scope CurrentUser
     ```
2. **Azure Account**:
   - Log in to your Azure account:
     ```bash
     Connect-AzAccount
     ```
3. **Key Vault Permissions (if using CMK)**:
   - Ensure the Key Vault has the necessary permissions for the script to access the encryption keys.

## Variables

Modify the following variables in the script as per your setup:

| Variable              | Description                                                                                   |
|-----------------------|-----------------------------------------------------------------------------------------------|
| `ResourceGroupName`   | The name of the resource group containing your VM.                                            |
| `VMName`              | The name of the target virtual machine.                                                      |
| `Location`            | The Azure region (e.g., `EastUS`).                                                           |
| `UseCustomerManagedKey` | Set to `true` to use customer-managed keys or `false` to use platform-managed keys.         |
| `KeyVaultId`          | The Azure Resource ID of the Key Vault (required if using CMK).                               |
| `KeyUrl`              | The URL to the specific encryption key in Key Vault (required if using CMK).                 |
| `DiskConfigs`         | An array of data disk configurations including disk name, size, storage type, and LUN number. |

## Script Overview

1. **OS Disk Encryption**:
   - Applies the specified encryption configuration to the OS disk of the VM.

2. **Data Disk Management**:
   - Creates and attaches data disks to the VM dynamically based on the `DiskConfigs` array.

3. **Error Handling**:
   - Provides detailed error messages for failed disk operations.

## How to Use

1. Clone or copy the script into a `.ps1` file:
   ```bash
   # Azure VM Disk Management with Encryption

This script dynamically applies encryption settings to both OS disks and data disks of an Azure Virtual Machine (VM). It supports both **platform-managed keys** and **customer-managed keys (CMK)** and automates the creation and attachment of multiple data disks.

## Features

- **Encryption Options**:
  - Platform-managed keys (default).
  - Customer-managed keys stored in Azure Key Vault.
- **Dynamic Data Disk Management**:
  - Add multiple data disks with customizable configurations.
  - Automatically attach disks to specified Logical Unit Numbers (LUNs).
- **Uniform Encryption**:
  - Applies the same encryption configuration to OS disk and all data disks.

## Prerequisites

1. **Azure PowerShell Module**:
   - Ensure the Azure PowerShell module is installed. Use:
     ```bash
     Install-Module -Name Az -AllowClobber -Scope CurrentUser
     ```
2. **Azure Account**:
   - Log in to your Azure account:
     ```bash
     Connect-AzAccount
     ```
3. **Key Vault Permissions (if using CMK)**:
   - Ensure the Key Vault has the necessary permissions for the script to access the encryption keys.

## Variables

Modify the following variables in the script as per your setup:

| Variable              | Description                                                                                   |
|-----------------------|-----------------------------------------------------------------------------------------------|
| `ResourceGroupName`   | The name of the resource group containing your VM.                                            |
| `VMName`              | The name of the target virtual machine.                                                      |
| `Location`            | The Azure region (e.g., `EastUS`).                                                           |
| `UseCustomerManagedKey` | Set to `true` to use customer-managed keys or `false` to use platform-managed keys.         |
| `KeyVaultId`          | The Azure Resource ID of the Key Vault (required if using CMK).                               |
| `KeyUrl`              | The URL to the specific encryption key in Key Vault (required if using CMK).                 |
| `DiskConfigs`         | An array of data disk configurations including disk name, size, storage type, and LUN number. |

## Script Overview

1. **OS Disk Encryption**:
   - Applies the specified encryption configuration to the OS disk of the VM.

2. **Data Disk Management**:
   - Creates and attaches data disks to the VM dynamically based on the `DiskConfigs` array.

3. **Error Handling**:
   - Provides detailed error messages for failed disk operations.

## How to Use

1. Clone or copy the script into a `.ps1` file:
```bash
# Variables
$ResourceGroupName = "<RESOURCE_GROUP_NAME>"       # Replace with your Resource Group
$VMName = "<VM_NAME>"                             # Replace with your VM name
$Location = "<LOCATION>"                          # Azure region, e.g., "EastUS"

# Encryption Configuration (Customer-managed key or platform-managed key)
$UseCustomerManagedKey = $true  # Set to $true for CMK; $false for platform-managed keys
$KeyVaultId = "/subscriptions/<SUBSCRIPTION_ID>/resourceGroups/<RESOURCE_GROUP_NAME>/providers/Microsoft.KeyVault/vaults/<KEY_VAULT_NAME>"  # Replace if CMK
$KeyUrl = "https://<KEY_VAULT_NAME>.vault.azure.net/keys/<KEY_NAME>/<KEY_VERSION>"  # Replace if CMK

# Data Disk Configurations
$DiskConfigs = @(
    @{ LUN = 1; DiskName = "DataDisk-LUN1"; DiskSizeGB = 128; StorageType = "Premium_LRS" },
    @{ LUN = 2; DiskName = "DataDisk-LUN2"; DiskSizeGB = 256; StorageType = "StandardSSD_LRS" }
)

# Encryption Settings
$EncryptionSettings = if ($UseCustomerManagedKey) {
    @{
        Enabled = $true
        DiskEncryptionKey = @{
            SourceVault = @{ Id = $KeyVaultId }
            SecretUrl = $KeyUrl
        }
    }
} else {
    $null  # Platform-managed encryption
}

# Apply Encryption to OS Disk
try {
    $VM = Get-AzVM -ResourceGroupName $ResourceGroupName -Name $VMName
    if ($EncryptionSettings) {
        $VM.StorageProfile.OsDisk.EncryptionSettingsCollection = $EncryptionSettings
        Update-AzVM -ResourceGroupName $ResourceGroupName -VM $VM
        Write-Output "Encryption applied to OS Disk of VM $VMName."
    }
} catch {
    Write-Output "Error applying encryption to OS Disk: $_"
}

# Add and Encrypt Data Disks
foreach ($Config in $DiskConfigs) {
    try {
        # Create Managed Disk
        $DiskProps = @{
            Location = $Location
            DiskSizeGB = $Config.DiskSizeGB
            Sku = @{ Name = $Config.StorageType }
            CreationData = @{ CreateOption = "Empty" }
            EncryptionSettingsCollection = $EncryptionSettings
        }
        $Disk = New-AzDisk -ResourceGroupName $ResourceGroupName -DiskName $Config.DiskName -Disk $DiskProps

        # Attach Disk to VM
        $VM = Get-AzVM -ResourceGroupName $ResourceGroupName -Name $VMName
        $VM = Add-AzVMDataDisk -VM $VM `
                               -Name $Config.DiskName `
                               -ManagedDiskId $Disk.Id `
                               -Lun $Config.LUN `
                               -Caching ReadWrite
        Update-AzVM -ResourceGroupName $ResourceGroupName -VM $VM

        Write-Output "Data disk $Config.DiskName added successfully at LUN $Config.LUN with encryption."
    } catch {
        Write-Output "Error adding data disk $Config.DiskName at LUN $Config.LUN: $_"
    }
}   
```bash
