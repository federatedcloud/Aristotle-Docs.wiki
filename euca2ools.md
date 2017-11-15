# Using `euca2ools`

`euca2ools` are the command-line tools which allow finer-grained control than can be achieved using the web console. They can be installed on any Linux machine (they don't have to be installed on an Aristotle instance).

## Setting up `euca2ools`

Instructions are [here on Cornell's Red Cloud wiki](https://www.cac.cornell.edu/wiki/index.php?title=How_do_I_download_credentials_to_use_with_euca2ools/API%3F)

The first bullet, about installing `euca2ools`, can be ignored if one is using Redcloud and launched one of the images with `euca2ools` installed already as indicated in its description.


## Registering an image

Registering an image to not be deleted on termination and to also have the right architecture (which can't be set via the webui and will default to i386) can be done from the command line:

	$ euca-register -n 'WRFChem-MPI' -d 'WRF-Chem image set up with MPI' -a x86_64 --root-device-name=/dev/sda --virtualization-type=hvm  -b /dev/sda=<snapshot_id>::false -s <snapshot_id>

Better information is available on the AWS website [here](http://docs.aws.amazon.com/AWSEC2/latest/CommandLineReference/ApiReference-cmd-RegisterImage.html), including links to changing the DeleteOnTermination attribute on-the-fly, should try:

	euca-modify-instance-attribute --block-device-mapping "/dev/sda=::false"

(extrapolated from [here](http://docs.aws.amazon.com/AWSEC2/latest/CommandLineReference/ApiReference-cmd-ModifyInstanceAttribute.html) via [here](http://docs.hpcloud.com/eucalyptus/4.2.1/euca2ools-guide/euca-modify-instance-attribute.html))
