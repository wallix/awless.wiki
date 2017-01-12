# `awless` commands

## awless help

Get main help from the CLI

    $ awless

Get help on a specific command

    $ awless help list

## awless list

You can list various resources:

    $ awless list instances
    $ awless list users --format csv
    $ awless list roles --sort name,id

Listing resources by default performs queries directly to AWS.
If you want, you can also query the local snapshot:

    $ awless list subnets --local

## awless show

Show details of resources

    $ awless show instance i-abcd1234
    $ awless show user AKIAIOSFODNN7EXAMPLE --local # List the subnets of your local cloud snapshot
        ...

## awless show revisions

Show the history of changes to your cloud
    
        $ awless show revisions # Last 10 revisions (= sync)
        $ awless show revisions -n 3 --properties # Last 3 revisions with their properties
        $ awless show revisions --group-by-week # Group changes by week

## awless sync

Synchronize your local snapshot with the current cloud infrastructure on AWS

    $ awless sync

## awless diff

Diff your local snapshot with the current cloud infrastructure on AWS

    $ awless diff

## awless ssh

Connect to instances via SSH

    $ awless ssh i-abcd1234 # Connect to instance by ssh using your keys stored in ~/.awless/keys
    $ awless ssh ubuntu@i-abcd1234 # Use a specific user
    
## awless history

Show or delete the history of commands entered in awless

    $ awless history show
    $ awless history delete

## awless whoami    

Display the current AWS user and account

    $ awless whoami
    
## awless config

Show config

    $ awless config









        

        



        
