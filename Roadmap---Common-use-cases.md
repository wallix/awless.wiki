This page describe a list of common use cases that we want to do easily, thanks to awless.

# Amazon Web Services use cases

## Creation of a EC2 instance + SSH

In `awless`: 

- Create a new instance+ssh and use user defaults for instance type, AMI... .

On AWS :

- Creation of an ec2 instance
- Configure security group for access through SSH from current public IP
- Generate a new ssh key / use an existing key for instance access
- Get the ssh configuration (instance public IP, key reference, default user)
- SSH into the instance

## Creation of a load-balancer

In `awless`:

- Select the instance(s) on which the application is deployed + the listening port (or fetch it from their configuration) + the domain name
- Add a load-balancer redirecting to this application

On AWS : 

- Create new load balancer
- If necessary generate new certificate for domain name
- Add the appropriate availability zones
- Configure the load balancer security group to listen on the Internet on ports 80 & 443
- Select the listeners
- Ensure that the security groups of the listening instances are configured to listen only from the load balancer.

## Instances Backup

In `awless`:

- awless backup my-instance-name

On AWS :

- ?