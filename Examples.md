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

## Upload a local file to S3

Create a storage object from a given local file with:

    awless create storageobject bucket=my-existing-bucket file=./todolist.txt

If you want to upload it with a different name than its local filename:

    awless create storageobject bucket=my-existing-bucket file=./todolist.txt name=todo.txt

List your newly uploaded file:

    awless ls storageobjects --filter bucketname=my-existing-bucket
