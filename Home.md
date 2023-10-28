EC2
----
-> Amazon EC2 provides scalable computing capacity in AWS cloud.

-> We can create instance according to our need and own configuration.

-> We can create as many as EC2 instance by configuring security, network and manage storage.

-> EC2 can se scaleup and scaledown.
-> EC2 instance is having two storage options : "EBS" and "instance store".
-> By default, max size to create EC2 instance in per region is 20. We can increase this limit by request in AWS.
	
	(By : TG)

Types of EC2 Instance =>
------------------------
1.General Purpose       -> Balance b/w compute, memory, networking . Normal Instance.
                        -> Series = A (medium + large) ,M (large) ,T (micro)
						
2.Compute Optimized     -> For high computational work.
					       For large batch activity
					       ML and Gameing.
					    -> Series = C series only.  
						
3.Memory Optimized      -> For higher memory.
					       For storage larger data set.
						   For high RAM
						-> Series = R (Normal/Average RAM), X (Max Ram), Z (Higher then R and X)
							
4.Accelerated Computing -> For ML , Graphical Processing Unit.
                        -> For graphical work.
						-> Series = P, G, F
						
5.Stoarge Based         -> For fast sequentail work such as read and write at same time.
                        -> Series = I, D, H
	(By: TG)


Pricing of EC2 instance =>
-----------------------------
1.On Demand- 
-> Bill based on a fixed rate per hours.
-> AWS recommanded using on-demand instance for applications with short-term irregular workload.
-> AWS itself does not terminate on-demand instances.
-> Scale up and down can be done.
-> For testing and devlopment purpose.
-> Bill will be paid after the use.
-> No advance pay, pay after use.
-> Pricing is per instance-hour, consumed for each time.
-> If instance is ON -> bill on.
-> If instance is Terminated -> bill off.
-> If instance is stoped -> we have to pay for attached EBS volume only.
-> Linux and ubuntu are based on hour + second billing.
-> Other instance are based on hour only.

2.Reserved Instance-
-> Can save 75% amount as compare with on-demand instance.
-> We have to pay earlier.
-> Reserved over 1-3 year term.
-> Types:
	1.Standard RI
		- For fixed instance configuration.
		- Discount : upto 75%
	2.Convertable RI
	    - Can be scaleup and scaledown.
		- Discount : upto 45% 
	3. Schedule RI
	    - For schedule task.
		- It enables you to purchase capacity reservations that re use on a daily, weekly, or monthly basis.
		- You pay, for the time that the instance are scheduled , even if you are not using them.

Question 1: We cannot change the region of reserved instance. 
            Yes



Question 2:  How can I change the configuration in Convertable RI
	-> through AWS management console.
				OR
	-> Get Reserved Instance Management Quota.



Question 3: Do I need to pay a fee when I exchange my Convertable RI
    -> No fee for change but fee for chanhe in configuration of instance will apply.
		
3.On Spot Instance-
-> AWS give its instances which are not in use on server.
-> It let you take advantage of unused EC2 instance.
-> For testing, learning.
-> AWS gives you 2 mins for retake its instances.
-> Discount : upto 90%

4.Dedicated host and dedicated instance.
Dedicated instance.=
-> These are run in a VPC or hardware that is dedicated to a single customer.
-> Your dedicated instance are physically isolated at the host hardware level from other instances of AWS.
-> In dedicated servers, only dedicated instances are available.
-> On demand, spot, reserved are not allowed.
-> Dedicated instance may share hardware with other instances from the same AWS account that are not dedicated instance.
-> Dedicated instance comes under on-demand instance.
-> Pay for dedicated instance on-demand save upto 70%.
Dedicated Host.=
-> It is a physical server with EC2 instance that is fully dedicated to your use.
-> The capacity of dedicated host depends on how many dedicated instance we launched on it.
-> Useful in the license of software which are m/c instance based.


EC2 Access =>
-------------
-> To access instance, you need a key and key pair name.
-> You can downlaod the private key only once.
-> The public key is saved by aws to match it to the key pair name, and private key when you try to login to the EC2 instance.
-> Withouit key pair you can't access instance via RDP or SSH.
 
	(By: TG) 

How to access EC2 instance from windows OS => 
-------------------------------------------
FROM CMD / GITBASH =>
-> Select the EC2 instance from AWS console -> Click on "Connect" -> Click on "SSH Client" -> Copy the ssh -i ubuntu@ ......... command
-> Open the folder where we download pem file
-> C:\Users\Kush\downloads> Paste the copied command of ssh -i ubuntu@......
OR
-> C:\Users\Kush\downloads> ssh -i public_ip

FROM Putty =>
-> Enter IP of instance and port = 22
-> Enter the path where ppk file exists on security tab.

FROM BROWSER =>
-> Select the EC2 instance from AWS console -> Click on "Connect" -> Click on "EC2 Instance Connect" -> click on "Connect".

Note:- The default AZ is different for all the instances of different users.

	(By: GS)

How to access EC2 instance from linux OS => 
-------------------------------------------
FROM Terminal =>
-> Select the EC2 instance from AWS console -> Click on "Connect" -> Click on "SSH Client" -> Copy the ssh -i ubuntu@ ......... command
-> In linux OS, we have give the permission to that ppk or pem file using chmod 400 ppk/pem name
-> Open the folder where we download pem file and open the terminal at that location.
->  Paste the copied command of ssh -i ubuntu@......
OR
->  ssh -i public_ip

	(By: GS)

How to write shell script to install mongodb while we create EC2 instance =>
---------------------------------------------------------------------------
-> Follow all the steps of creating or launching EC2 instance.
-> In advance option we have an option as "User data"
-> We have to write our shell script here.
	#!/bin/bash
	ALl the command to install mongodb in ubuntu.
-> Lauch instance.
This script always run as root user.

	(By: GS)

Security Group =>
------------------
-> It is just a firewall
-> Maintain the request IN / OUT requests on instance.
-> We can create our own Security Group.
-> We can add or remove SG without any downtime.
-> To create a SG -> click on SG from AWS console -> Create new SG there by specifing SGname, description, VPC, inbound and outbound rule.
-> Through SG we can not denny any incoming request from any IP address.
-> We only allow to restrict the outgoing request.

	(By: GS)

How to connect windows AMI EC2 instance from windows OS =>
----------------------------------------------------------
-> Lauch windows OS AMI.
-> Click on "Connect" -> Click on "RDP cilent" -> Download Remote desktop file -> Open the download file -> it will ask password.
-> To get the password -> click on "get password" -> Upload the key file -> get password.

Second Method->
-> By connect through RDP by passing username and password.

	(By: GS)

How to connect windows AMI EC2 instance from linux OS =>
----------------------------------------------------------
-> By instal any software such as remina
-> Pass all the details.

	(By: GS)

How to allocate elastic IP address =>
--------------------------------------
-> Select Elastic IP from aws console -> click on "Allocate Elastic IP" -> Enter any tag name on that IP ->Click on "Allocate"
-> Select the Elastic IP from console -> click on "Actions" -> Click on "Assocaite Elastic IP address" -> Select the "Instance"  OR Enter the Private IP address -> Assocaite.
-> Charges of Elastic IP address.
	1. If we create EIPs and not allocate to any instance then charges apply.
	2. If we allocate that EIPs to any instance and that instance is in stoped mode then charges apply.
	3. We can create 5 EIPs from AWS and we can increase the limit by request mail.
Note: Private IP will always remains same but Public IP will change while restart. Hence, we allocate Elastic IPs.

	(By: GS)

How to detech elastic IP address =>
--------------------------------------
-> To release EIPs we have to detech EIPs from instance and then we can release it.
-> Select the EIP -> Click on "Action" -> Click on "Deaccosiate EIP" -> Click on "Release EIP".

	(By: GS)

EBS vs Instance Storage vs ROOT =>
----------------------------
1.EBS -
-> It can be replicate from one AZ to another AZ through AMI.
-> Network attached storage.
-> EBS storage is attached WITH EC2.
-> EBS can be save at the time of EC2 termination.

2.Instance Storage
-> Physically attached to host server.
-> Faster.
-> Data not lost when OS is rebooted.
-> You can't detech it.
-> Not useful for long term data.
-> EBS storage is attached IN EC2.

3.RootVolume
-> Primary storage.
-> It contains OS, and other file system.
-> It os often created from AWS AMI at the time of launch.

	(By: TG)

How to create elastic block storage volume =>
---------------------------------------------
There are 7 types of EBS
1.General Purpose SSD (gp2)
2.General Purpose SSD (gp3)
3.Provisioned IOPS SSD (io1)
4.Provisioned IOPS SSD (io2)
5.Cold HDD (sc1)
6.Throughput Optimized HDD (st1)
7.Magnetic (standard).

-> From AWS console -> Elastic Block Store -> Volumes -> create volume -> Now select-
	1.Volume Types
	2.Size of volume.
	3.IOPS {default set based on volume type}
	4.Select AZ on which our instance is present on which we add EBS.
	5.Add tag for info.

-> I have an EC2 instance with subnet of ap-south-1a which have a ROOT valume of 8 GB and have additinal volume of ROOT EBS volume of 6GB.
-> Also I have created a EBS of 8GB in same AZ.
-> To add EBS with instance -> From Volume tab select the EBS volume -> click on "Actions" -> "Attach Volume" -> Select the instance on which we add EBS.
-> We can check by command = lsblk
-> To use this attached volume -> formate the attached EBS through mkfs.ext4 /dev/EBS name (from lsbkl based on size) -> create a directory  -> mount /dev/EBSname /directoryName/
-> To check -> mountpoint /directoryName
	it shows directoryName is mount point.
-> To unmount -> umount/directoryName. This command only unmount the EBS not detech it from instance. To detech it we have to detech it from console.

This EBS volume attached and when we restart our instance our EBS will deteched automatically.
We can fix this parmanently using fs tab.

Note: 1.We can add multiple EBS to our CPU.
      2.Provisioned IOPS SSD (io2)
		can be attached with multiple EC2 instances.
	  3.EBS must be in same AZ of as instances.
	  4.We can up/down the size of EBS.
	  5.We can trsnsfer EBS from one AZ to another using snapshot.
	  
	(By: GS)
	  
How to modify size of EBS =>
-------------------------------
-> Select the EBS -> Action -> Modify volume.

Note: 1. We can only upsize the EBS.
      2. After upsize the EBS, the EBS size will updated in lsblk but not in df -h
	  3. To upsize this -> resize2fs /dev/EBSname.

How to downsize the EBS-?
	By creating small size of EBS and transfer the data .

	(By: GS)
	
How to increase ROOT volume =>
------------------------------
-> Select the instance -> storage -> slect the volume which we need to increase -> action -> modify volume -> increase the size.
-> Now size updated in lsblk but not in df -h
-> For root volume,we need to increase the partion of volume using-
	growpart /dev/RootVolumeNamewithoutLstNumver lastNumberOfRootVoume
-> resize2fs /dev/EBSname.
	
	(By: GS)
	
	
How to attach one EBS to multiple EC2 instances =>
---------------------------------------------------
I have 2 ec2 instances and 1 ebs in same AZ.
Attach 1 ebs to 1 ec2 then attach to 2 ec2.
No need to formate the EBS volume otherwise the volume will empty.

	(By: GS)

How to create snaphot of volume =>
-----------------------------------
-> Select the volume for which we create snaphot -> Action -> create snapshot.
-> Encrypted volume always create encrypted snapshot.

	(By: GS)
	
Lifecycle management / How to automate sanpshot creation =>
-------------------------------------
-> Lifecycle management is a UI based AWS console service which is used to automate snapshot creation.

	(By: GS)
	
Recycle bin for snapshot and AMI =>
-------------------------------------
-> We have to create retention rule.
-> Snapshots -> Recyle Bin -> create retention rule -> enter details based on requirement. -> create.
-> I have deleted any sanpshot -> Recycle bin -> resource -> here we will find our deleted sanpshot based on the details which we provide in retention rule

	(By: GS)
	
How to copy snaphot from one region to another region =>
---------------------------------------------------------
-> I have two regions mumbai and N.virginia
-> In mumbai region I have a snaphot -> snapshot -> action -> copy snapshot -> enter the details.
-> We can not copy volume directly.

	(By: GS)
	
How to create AMI =>
-------------------
-> Select the ec2 instance -> action -> image and templates -> create image.

	(By: GS)
	
How to share AMI from one account to another account =>
------------------------------------------------------------
-> Select the AMI -> action -> edit AMI permission -> enter the account ID -> share.
We can copy AMI from one region to another =>
-> Select the AMI -> action -> copy ami

	(By: GS)
	
How to delete AMI from AWS =>
-----------------------------
-> select AMI -> action -> deregister -> confirm and deregister.

	(By: GS)

EC2 status check =>
--------------------
-> By default, AWS EC2 service performs automated status check every 1 min.
-> Status check is in-built in aws EC2.
-> It can't be delete, configure, disable.
-> EC2 service can send its metric data (status) to AWS cloud watch every 5 mins.It is enabled by default and its free.
-> If we want that EC2 sends metric data to cloud watch every minute, then we have to pay the charges.
-> We can recieve these status on e-mail.

	(By: TG)
	
EC2 termination =>
-------------------
-> When you terminate EC2 instance, the status like Running -> shutting down -> terminated.
-> By default, EBS root volume will be deleted at the time of deletion.
-> But we can save our root volume or other added volume by modifiying the 'Delete on Termination' attribute during EC2 Launch.
-> We can enable 'EC2 Termination Protection' against accidental termination.

	(By: TG)

EC2 metadata =>
-------------------
-> IPV4, IPV6, DNS hostname, AMI_id, instanceId, instanceType, publicKey, securityGroup etc are metadata.
-> These metadata are not encrypted.
-> We can get these metadata from AWS management console and AWS shell by- http://169.254.169.254/latest/metadata.

Placement Groups =>
----------------------
-> It is a logical grouping or cluster of instance in selected AWS region.
-> It is of 3 types-
1.Cluster = Low latencey + single AZ.
			Means all EC2 will be in same RACK and same AZ.
			Pros : Great N/W ( 10 GBPS)
			Cons : If RACK fail, all instances get lost.
2.Spread =  Place small group of instance acorss underlying H/W.
			Group of EC2 instances in multiple or different AZs under a RACK.
			Pros : Can spread acorss multiple AZ.
			       Low risk in case of failure.
		    Cons : Limited to 7 instance per AZ.
3.Parition = Spread instance acorss many different partition within AZ.
		     Can have 7 partitions per AZ.
			 Upto 100 EC2 instances in per partition.