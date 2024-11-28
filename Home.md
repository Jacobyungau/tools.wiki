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

################################

How It Works:
Uniform Encryption:

Encryption settings (platform-managed or customer-managed) are applied to OS Disk and data disks.
Dynamic Disk Management:

Automatically configures and attaches all disks from $DiskConfigs.
Key Options:

Customer-Managed Key: Specify KeyVaultId and KeyUrl.
Platform-Managed Key: Default encryption; no additional settings.
Centralized Configuration:

Encryption logic and disk configurations are clearly separated for easy modification.
Replace Placeholders:
<RESOURCE_GROUP_NAME>: Your Azure resource group name.
<VM_NAME>: Your virtual machine name.
<LOCATION>: Azure region (e.g., EastUS).
<SUBSCRIPTION_ID>, <KEY_VAULT_NAME>, <KEY_NAME>, <KEY_VERSION>: Key Vault details for customer-managed encryption.
Example Output:
For customer-managed encryption:

vbnet
Copy code
Encryption applied to OS Disk of VM MyVM.
Data disk DataDisk-LUN1 added successfully at LUN 1 with encryption.
Data disk DataDisk-LUN2 added successfully at LUN 2 with encryption.

