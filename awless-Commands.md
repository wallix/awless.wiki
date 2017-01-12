# awless list

# awless sync

# awless diff




Get main help from the CLI

    $ awless

Get help on a specific command

    $ awless help list

Show config

    $ awless config



Diff your local cloud to the remote one




Show details of resources

    $ awless show instance i-abcd1234
    $ awless show user AKIAIOSFODNN7EXAMPLE --local # List the subnets of your local cloud snapshot
        ...
        
Show the history of changes to your cloud
    
        $ awless show revisions # Last 10 revisions (= sync)
        $ awless show revisions -n 3 --properties # Last 3 revisions with their properties
        $ awless show revisions --group-by-week # Group changes by week
        
Connect to instances via SSH

        $ awless ssh i-abcd1234 # Connect to instance by ssh using your keys stored in ~/.awless/keys
        $ awless ssh ubuntu@i-abcd1234 # Use a specific user

Show or delete the history of commands entered in awless

    $ awless history show
    $ awless history delete
        
Display the current AWS user and account

    $ awless whoami