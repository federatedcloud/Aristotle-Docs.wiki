## EBS Images

You are typically going to want to persist your EBS images. Be aware that if they are  _terminated_ (in the web interface or via the command line) they'll be destroyed; to avoid this, you should indicate that they are _not_ to be deleted on termination; this can be done when launching an EBS instance (it is a checkbox under "advanced options" when you launch an image; if you uncheck the box for "root directory" then the underlying volume will survive termination of its instance). It can also be done while the instance is running, using the command-line tools (explained [here](euca2ools)).

## Authentication

By default, when you start a Linux instance you pick ssh credentials to be inserted into the directory of the root user, which you can use to log in, as root. However, this isn't the best practice for _users_ of a Linux machine, particularly when multiple people wish to access the machine. We can set up an instance to allow access to CAC accounts so that users can log in as normal users.

(from the syswiki) To set up LDAP, so that users with CAC accounts can log in, do this while logged in as root:

1) `yum -y install pam_ldap pam_krb5`

2) Copy the attached [krb5.conf](https://www.cac.cornell.edu/syswiki/index.php?title=Krb5.conf) and [nslcd.conf](https://www.cac.cornell.edu/syswiki/index.php?title=Nslcd.conf) to /etc (to keep permissions it is best to paste the contents of those files into the existing versions in /etc; if you want to keep the old files, first do something like `$ cp <file_name> <file_name>.old`)

3) `systemctl start nslcd`

4) `authconfig --enableldap --enablekrb5 --update`

5) Make sure /etc/ssh/sshd_config says:

	PasswordAuthentication yes

	AllowUsers root <user1> <user2>

6) If not, update sshd_config and restart sshd

	systemctl restart sshd 

7) Create user directories for them, so that they will be `cd`ed to them when they log in, eg (assuming one wishes the Linux group for the home directories to be the project group):

	$ mkdir /home/fs01
	$ mkdir /home/fs01/<account_id>
	$ chown <account_id>:<project_id> /home/fs01/<account_id>/

#### But what if a user needs root access?

The best way to allow privileged access to users is via `sudo`, which is documented [here](http://www.sudo.ws/intro.html). You edit the sudoers file with `visudo`, which is used in the same way as the `vi` editor:

	$ visudo

The bottom of the file this opens contains some examples. If one is to give `ALL` permission to a user, by giving them a line like that given to `root`, one should typically ensure that a password is required (which is the default).
