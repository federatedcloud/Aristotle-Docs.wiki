Linux Instances can be created and maintained on Aristotle using the OpenStack Web Interface.  This documentation assumes a basic understanding of [[OpenStack Basics]], so please review that page as needed.  If you are **new to Linux**, you are highly encouraged to read this [Linux Tutorial](https://www.cac.cornell.edu/wiki/index.php?title=Linux_Tutorial) first.  It is also a good idea to be familiar with the [Linux Tutorial](https://www.cac.cornell.edu/wiki/index.php?title=Linux_Tutorial) if you have not previously done **Linux system administration**, which is an assumed prerequisite to managing Linux Instances.  Additionally, you may find the [Introduction to Linux](https://cvw.cac.cornell.edu/Linux/) topic on the [Cornell Virtual Workshop](https://cvw.cac.cornell.edu/topics) helpful.

## Creating a New Linux Instance

1. [[Log in|OpenStack-Basics#web-interface]] to the OpenStack Web Interface
2. If you have not already, create a key pair
3. If you have not already, create a security group.  Note that your security group should include the inbound SSH rule so you can connect to it.
4. **Optional:** Set up a [[Private Network|Networks#Private Networks]]
5. Select Launch Instance from the Instances page, follow the instructions for [[launching a new instance|OpenStack-Basics#launch-an-instance]], and select one of the a CentOS or Ubuntu images under the Source tab
6. **Optional:** [[Create and attach a Volume|OpenStack-Basics#create-and-attach-a-volume]]
7. **Optional:** Associate a [[Floating IP address|Networks#Floating IP Addresses]] (requires a [[Private Network|Networks#Private Networks]])

Now that you have created and launched an instance, your next steps will be to connect to it and set up a new user account.

## Accessing Instances

First, establish access to your instance using `ssh`, possibly including X Windows for remote graphical display. If you are at all unfamiliar with Linux, we recommend following the [Linux Tutorial](https://www.cac.cornell.edu/wiki/index.php?title=Linux_Tutorial).  The main requirements for logging in to your instance using secure shell are:
* The security group for your instance must permit SSH connections (TCP port 22) from your current IP address.
* You must use the private key that matches the public key in the key pair you specified when launching the instance.
* You must log in to your instance using the correct initial account name.  For CentOS this is <tt>centos</tt> and for Ubuntu it is <tt>ubuntu</tt>.

To log in through SSH, specify the key pair file (for example <tt>my_key.pem</tt>),
account name and IP address as follows:
```
  ssh -i my_key.pem <account>@<IP address of your instance>
```
Note: Transferring files can also be done over `ssh`.  See the `scp` and `sftp` commands, or programs like [WinSCP](//winscp.net/eng/index.php) and [similar software for Mac OS X](//apple.stackexchange.com/questions/25661/whats-a-good-graphical-sftp-utility-for-os-x).

## Initialize and Mount a Volume

The instructions here are for formatting and mounting attached volumes, though steps like these can only be performed if you have allocated and attached the volume through OpenStack, which can be done while the instance is running.

**Note:** These instructions assume you are the root user. If you are not (such as on Ubuntu), then you may need to prepend sudo where appropriate.

1. Set up file system:
```
    mkfs.ext4 /dev/vdb
```
2. Make a directory where device will be mounted, for example "sratch":
```
    mkdir /scratch
```
3. Mount the device:
```
    mount /dev/vdb /scratch
```
4. To have the mount automatically renewed after reboot, add an fstab entry (this is a little dangerous)
    * `vim /etc/fstab`
    * Add a line with tab separations between four fields: disk device, mounted location, "ext4", "defaults":
```
        /dev/vdb /scratch ext4 defaults
```

## Setting Up Your Linux Instance

The standard Linux instances are fairly barebones. Here's some things you may want to install on the basic CentOS instance, with yum commands to do it

	yum install -y wget # For downloading from the command line
	yum install -y mlocate # Quick file search using 'locate'
	yum install -y python-pip # For installing python packages

### Python3.4

Python 3.4 is now available in the EPEL repository, so you can just get it like this then you download and install pip3.4:

	$ yum install python34
	$ wget https://bootstrap.pypa.io/get-pip.py
	$ python34 get-pip.py

Note that doing this seems to make pip3.4 the default pip; to avoid that you could simply `yum reinstall python-pip` or just install the pip from the EPEL repo last.
