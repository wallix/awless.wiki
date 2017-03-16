* [Attach/Detach policies, groups and users](#attach/detach-policies-groups-and-users)
* [Upload a local file to S3](#upload-a-local-file-to-S3)
* [Create and SSH to instance with a locally generated keypair](#create-and-SSH-to-instance-with-a-locally-generated-keypair)

## Attach/Detach policies, groups and users

Define a policy for a user:

    awless attach policy user=jsmith arn=arn:aws:iam::aws:policy/AmazonEC2FullAccess

You can remove the association by reverting the previous action:

    awless revert {execution_id}

or explicitly 

    awless detach policy user=jsmith arn=arn:aws:iam::aws:policy/AmazonEC2FullAccess

As well as a user you can define a policy for a group:

    awless attach policy group=admins arn=arn:aws:iam::aws:policy/AmazonEC2FullAccess

Add a user to a group via:

    awless attach user name=jsmith group=admins

Revert the action with `awless revert` or explicitly with:

    awless detach user name=jsmith group=admins
## Upload a local file to S3

Create a storage object from a given local file with:

    awless create storageobject bucket=my-existing-bucket file=./todolist.txt

If you want to upload it with a different name than its local filename:

    awless create storageobject bucket=my-existing-bucket name=todo.txt file=./todolist.txt

List your newly uploaded file:

    awless ls storageobjects --filter bucketname=my-existing-bucket


## Create and SSH to instance with a locally generated keypair 

To create the new instance we want to SSH in, we are going to use an `awless` [template](https://github.com/wallix/awless/wiki/Templates):

    # Create a security group for the new instance
    group = create securitygroup vpc={securitygroup.vpc} description={instance.name} name=ssh-from-internet
    # Authorize accesses from the Internet to TCP 22 (SSH) in this security group
    update securitygroup id=$group inbound=authorize protocol=tcp cidr=0.0.0.0/0 portrange=22
    # Create a new keypair for this instance
    keypair = create keypair name={keypair.name}
    # Finally, create the instance in this security group with this keypair 
    create instance subnet={instance.subnet} image={instance.image} type={instance.type} key=$keypair name={instance.name} count=1 group=$group 

You can find this template on the [awless-templates repository](https://github.com/wallix/awless-templates): https://github.com/wallix/awless-templates/blob/master/create_instance_ssh.awless

You can run this template with

    awless run ./create_instance_ssh.awless
    
Then fill the required parameters (*vpc* and *subnet* in which the instance should be created, instance *name*, keypair *name*).
Note that the *subnet* must be *public* (`awless update subnet public=true`) in order to be able to access to the new instance from the Internet.

When you validate the execution of the template, a new SSH key will be generated **locally** on your computer, and stored in `~/.awless/keys/keyname.pem`.
After a few seconds, you can connect to the instance by simply doing:

    awless ssh @my-instance-name