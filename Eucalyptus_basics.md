# Introduction to Eucalyptus

Eucalyptus is an open-source cloud stack (basically a bunch of software which runs a cloud of Virtual Machines) compatible with the Amazon Web Services (AWS) Elastic Compute Cloud (EC2). Hewlett Packard purchased Eucalyptus in 2015 and added it to the Helion cloud division; the current version is Eucalyptus 4.4 and is being maintained by [DXC Technology](https://en.wikipedia.org/wiki/DXC_Technology). Of particular interest to us is that:

* Eucalyptus behaves like EC2 (technically, duplicating the behaviour of the API); this doesn't just mean familiarity with one means familiarity with the other, it also means that the EC2 documentation--which may be more complete than the Eucalyptyus documentation--is very helpful, too.
* Eucalyptus is relatively easy to move your virtual machines between EC2 and Eucalyptus. This is great when one might need the extra scale or instance variety available on EC2, or to take advantage of their spot-pricing model.

#### Useful Links

* [Amazon's EC2 page](http://aws.amazon.com/documentation/ec2/)
* [Eucalyptus page](http://eucalyptus.com) (will redirect to current master page)

## The basic idea

A cloud acts like a black box in which you can demand that computers are created; you can access these computers remotely, or have them shut down (or altogether deleted!) on-command. These computers are _virtual machines_ (VMs), but in nearly all cases you can think of them as computers which aren't near you, which you have to access remotely. The cloud stack--Eucalyptus, for us--manages the creation, operation, maintenance, shut down, etc, of the VMs. As Eucalyptus uses the EC2 terminology, we will introduce (paraphrasing the AWS definitions reachable from the glossary link below) a few key terms which will be referenced repeatedly:

* __Volume__: Basically a collection of data (which will be a file somewhere) but typically has the functionality of a formatted hard drive and can host a file system, so can be the root partition of a VM that can be booted, or could act like an extra disk that can be mounted by a VM. Volumes are charged for according to their size and for how long they are stored.
* __Snapshot__: a copy-in-time of a volume. If it is a bootable volume, this can be registered as an image. A snapshot is associated with a volume, so each snapshot is billed as a volume.
* __Image__: an entity which corresponds to a bootable snapshot which has been _registered_ as an image, which means you can ask the cloud controller to boot it up. As the registration is really just telling Eucalyptus that the snapshot can be made into a VM, an image is only billed for its underlying volume (ie, the volume corresponding to the snapshot which was registered as the image). Images can be set for availability only within a given Aristotle project, or more generally
* __Instance__: an instantiation of an image, ie, the VM you get when you request an image be booted. Instances are charged for the core-hours they are running: note that unless they are _stopped_ in Eucalyptus, they are still billed even if you shut them down using shutdown functionality by logging into the VM itself because Eucalyptus doesn't release the hardware devoted to them--the cores and RAM--unless it is specifically told to release them.
* __EBS Image__: Elastic Block Storage Image; this is an image where changes you make are persisted to the underlying volume so that, upon starting it up again, you will see those changes still in evidence. You are charged for the space required to store the underlying volume.
* __Instance-store image__: this is a special sort of image from which instances can be made and changes _not_ persisted, so that as soon as the image is stopped, any changes are lost. Typically these boot faster and are less complicated to manage; additionally, they do not incur a storage cost.

You will mostly be working with instances, but understanding the terminology is necessary if you are to create and manage instances.

#### Useful links

[EC2 glossary](http://docs.aws.amazon.com/general/latest/gr/glos-chap.html)

## Dealing with your images

### Point-and-click

Much of the management of your images can be done via the web interface, where you log in with:

* __Account name__: the project_id for your project, with any underscore removed. Typically, for Aristotle, these are `aristotleXXXX` where `XXXX` is a four-digit number with leading zeroes.
* __Username__: this is your CAC username (which is likely your netID if you are a Cornell person, or `specYYY` if you are an external user)
* __Password__: this is your CAC password (not the Cornell password associated with CIT services).

Once logged in, you can access the functionality to create volumes, make snapshots of your volumes, register images and launch instances.

[CAC Eucalyptus 4 web interface](https://euca44.cac.cornell.edu/)

### From the command-line

A more powerful, but also more complex, method for accessing your instances is via the `euca2ools` package, which, when set up with the right credentials exposes the same functionality as the AWS EC2 command line interface, with each corresponding command prepended with `euca-`; for example, the EC2 command `register-image` is, in Eucalyptus, `euca-register-image`.

### Instances

### EBS Images

Most probably, you will often be using an EBS image on which you have installed software. An EBS instance corresponds to an underlying volume which has been registered as an image (remember that this means a snapshot of a volume has been made--which is, itself, a volume--and it's then been registered as an image). When you shut down that instance, it can be restarted, at which time you can also change the number of cores associated with that instance.

The instance_id of an EBS instance persists through shutdowns and restarts. If you _terminate_ your EBS instance, by default it will be deleted. To prevent this, you can either set the `TerminateOnDelete` bit to `false` using Euca2ools as mentioned [here](euca2ools) or else when launching the instance, go to the "advanced" tab before launch and uncheck the "terminate on delete" checkbox for the root volume.

Once an instance is set so that its volume is not deleted when the instance is terminated, obviously this can result in higher storage costs; for those EBS volumes you no longer want, you can delete them through the "Volumes" section of the euca44 interface, or else use `euca2ools` to delete them.

### Data volumes



#### Useful links:

[euca2ools guide](https://docs.eucalyptus.com/eucalyptus/latest/#euca2ools-guide/index.html)
[euca2ools page on this wiki](euca2ools)
