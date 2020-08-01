Welcome to the Azure-204 wiki!
Az -204

Chapter 1 : 

		○ Provisioning MS Azure - Virtual Machines
	
		○ Create an azure portal account
	
		○ Using Azure CLI, Power shell
	
		○ Create a VM with Azure CLI and Power shell
	
		○ Using Cloud Shell
	
		○ Understanding Virtual Machine States - Life cycle of VM


VM Components

	• Image 
	• Network
	• Storage -- Blob storage (default storage for the OS recovery) and additional Blob storage for Application Management

Steps before creating a Virtual Machine

	1. Create a Resource Group
	2. Create a Virtual Network (V-Net) and Subnet. (if we don’t specify Azure will create with default settings, generate IP Scheme).
	3. Managed Storage.

Things to consider for creating a VM
	1. Define Basics : While creating VM provide Subscription, Resource Group, Name, Region, any Availability sets/Zones.
               provide IP scheme, Admin login (User Id & Password)
  2.   Configuration Disks: Attach a new disk or an Existing Disk.
	3. Configure Networking : Create a V-Net (new or existing) and a subnet inside a V-Net. Provide a Public IP and assign to a Network Security Group(NSG).

Additional Configuration Steps:
	1. Management  : Additional options for diagnostics, auto vm shutdown and Backups
	2. Advanced : Application that provide post deployment configuration and automations. Power shell DSC etc
	3. Tags : Key value pair set to assign the VM resources.


Steps to Create VM
	1. Create a V-Net and Subnet
	2. Create a VM in the Azure Portal
	  2.1 Windows VM
	  2.2 Linux VM
	3. Connect Windows VM using RDP remotely
	4. Connect Linux VM using Secure Shell (SSH)
	
Create VM in azure portal


Create V-Net and Subnet

note : Service endpoints policies ,firewall will be managed at V-Net level

Click  Review + Create, go to notification and see the created V-Net.


Create VM Steps:


Disks


Networking 


Upon selecting  "NSG- advanced"


Upon enabling "Load Balancer"


Management 



Steps after creating a Virtual Machine 
