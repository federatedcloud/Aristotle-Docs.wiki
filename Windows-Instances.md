Windows Instances can be created and maintained on Aristotle using the OpenStack Web Interface.  This documentation assumes a basic understanding of [[OpenStack Basics]], so please review that page as needed.

## Creating a New Windows Instance

1. [[Log in|OpenStack-Basics#web-interface]] to the OpenStack Web Interface
2. If you have not already, create a key pair
3. If you have not already, create a security group.  Note that your security group should include the inbound RDP port (3389) rule from at least your current IP address so you can connect to it.
4. **Optional:** Set up a [[Private Network|Networks#Private Networks]]
5. Select Launch Instance from the Instances page, follow the instructions for [[launching a new instance|OpenStack-Basics#launch-an-instance]], and select one of the Windows images under the Source tab
6. **Optional:** [[Create and attach a Volume|OpenStack-Basics#create-and-attach-a-volume]]
7. **Optional:** Associate a [[Floating IP address|Networks#Floating IP Addresses]] (requires a [[Private Network|Networks#Private Networks]])

## Accessing Instances

* Make sure your security group allows access to RDP port (3389) from your current IP address.
* The first time you start a Windows instance it may take up to 10 minutes or more from pushing the start button, depending on the size of the instance, before you can log in.
* After your instance is running you should be able to Remote Desktop into it.
* To log in to a Windows instance:
    1. Wait until the OpenStack Web Interface says the instance is running
    2. Select instance -> Actions -> Retrieve Password
    3. Select your Private Key File (that you created when you created a Key Pair) and select <tt>Decrypt Password</tt>.  The password for user Administrator will be displayed. 
    4. You can then log in to the Windows instance using Microsoft's Remote Desktop program for Windows or Mac, or with rdesktop for Linux. The name of the computer in Aristotle is simply the public IP address of the instance (e.g., 128.84.8.42).
* We '''highly recommend''' you create a new Administrative account.  For more information, see the [[Create New Users|Windows Instances#Create New Users]] section below.

## To Do On First Login

After you have launched a Windows Instance, there are a few recommended steps you take when you first log in, which are included in the below sections:  [[Create New Users|Windows Instances#Create New Users]] and [[Security and Updates|Windows Instances#Security and Updates]].  The [[For Convenience|Windows Instances#For Convenience]] section should also be considered as helpful suggestions, but not essential.

### Create New Users
We '''highly recommend''' you at least create a new account with Administrative privileges which will persist if you stop and restart an instance. The default Administrator account password will change each time the instance is stopped and restarted, so it should not be reused after initial login. Accounts for users can also be created as you would normally do in Windows:

1. Go to Control Panel > User Accounts > Add or remove user accounts
2. Create accounts for all desired users as administrators
3. For each account, assign a temporary password, such as "changeme"

If you create a new Admin or user account on the machine, the account and password are retained when stopping and starting the instance.  If you stop the instance, the default Administrator account password gets reset when you start the instance. You can get the password the same way as previously described.

### Security and Updates

These steps help to keep your system up-to-date and secure, and are **strongly recommended**.

* Turn on Automatic Updates in Settings > Updates & security and Check Updates
* Turn on Real-time protection in Settings > Updates & security > Windows Defender
* Open Windows Defender and Update definitions under the Update tab to get the latest virus definitions

### For Convenience

* Select "Work Network" when prompted by the network dialog
* Turn off messages about not having performed a backup in Control Panel > System and Security > Action Center

## Initialize and Mount a Volume

First, [[logon to your instance|Windows Instances#Accessing Instances]], then follow the steps below for using either a GUI or PowerShell below depending on your preference.

### GUI

1. Open command prompt (run as administrator)
2. Type <code>diskmgmt</code> and press Enter
3. Right-click on <tt>Unknown Disk</tt> and select <tt>Online</tt>
4. Right-click again on <tt>Unknown Disk</tt> and select <tt>Initialize Disk</tt>
    * Check Disk you want to add, Check GPT select <tt>Next</tt>
5. Right-click on <tt>Unallocated Disk</tt> (area has a black strip over it), select <tt>New Simple Volume</tt>
6. Take all defaults unless you want to change drive letter and/or add volume label
7. Select <tt>Finish</tt>
8. Open File Explorer and verify that the new drive is there

### PowerShell

1. Open PowerShell (run as administrator)
2. Type the following:
```PowerShell
  get-disk #write down number of the offline disk you will need it
  Initialize-Disk -Number 1
  New-Partition -DiskNumber 1 -UseMaximumSize -AssignDriveLetter #write down the number of the partition number will be using this for formatting
  Get-Partition -DiskNumber 1 -PartitionNumber 2 | Format-Volume -FileSystem NTFS -NewFileSystemLabel temp #For New label you can name it whatever you want or you don’t need to add it if you don’t want disk label.
```
