# `awless` commands

## awless help

To get the main help from the CLI

    $ awless

To get help on a specific command

    $ awless help list

## awless list

To list resources:

    $ awless list vpcs
    $ awless list subnets
    $ awless list instances
    $ awless list roles
    $ awless list policies
    $ awless list groups
    $ awless list users
    
You can specify the format in which `awless` display the results (for now, csv or table):
    
    $ awless list users --format csv
    
`awless` can sort the results according to one or more columns :

    $ awless list instances --sort state
    $ awless list roles --sort name,id

Listing resources by default performs queries directly to AWS.
If you want, you can also query the local snapshot:

    $ awless list subnets --local

## awless show

To show details of resources

    $ awless show vpc vpc-id
    $ awless show subnet subnet-id
    $ awless show instance instance-id
    $ awless show role role-id
    $ awless show policie policie-id
    $ awless show group group-id
    $ awless show user user-id

`awless` can also show the details of resources from your local snapshot

    $ awless show user AKIAIOSFODNN7EXAMPLE --local
    

## awless sync

To synchronize your local snapshot with the current cloud infrastructure on AWS

    $ awless sync
    
With the verbose flag (--verbose or -v), `awless sync` will display what is fetched from AWS.

    $ awless sync --verbose

## awless diff

To diff your local snapshot with the current cloud infrastructure on AWS

    $ awless diff
    
`awless diff` will not display anything if your local snapshot is identical with the cloud infrastructure on AWS.

With the `--properties` or `-p`, `awless diff` will also take into account the resource properties when diffing.

    $ awless diff --properties 

## awless show revisions

To show the history of changes to your cloud.
    
      $ awless show revisions # Last 10 revisions (= sync)
      
By default, `awless show revisions` takes into account the 10 last revisions (= snapshots) of the cloud. You can change the number of revision by using the `--number` or `-n` flag.

      $ awless show revisions --number 3
      
With the `--properties` or `-p`, `awless` will show the revisions taking into account also the resources properties.

By default, all revisions are collapsed in one diff. But you can change this behavior using the `--group-by-week`, `--group-by-day` or `--no-group` flags. 

      $ awless show revisions --group-by-week # Group changes by week

## awless ssh

To connect to instances via SSH

    $ awless ssh i-abcd1234
    
`awless` automatically find in the instance property the ssh key that must be used to connect to this instance.
This key has to be stored in `$AWLESS_HOME/keys`

`awless ssh` will try several default users to connect to the instance (*e.g.*, `ubuntu`,`ec2-user`, `root`...).
But you can also specify the user that will be used.

    $ awless ssh my-user@i-abcd1234
    
## awless history

To show the history of commands entered in `awless`

    $ awless history show
    
To empty this history 

    $ awless history delete

## awless whoami    

To display the current AWS user and account

    $ awless whoami
    
## awless config

To show `awless` config

    $ awless config





        

        



        
