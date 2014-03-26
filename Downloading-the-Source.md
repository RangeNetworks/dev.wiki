Several software components are needed to actually create a usable mobile network. To efficiently manage them, we've prepared some scripts to automate the clone, pull, branch and build operations.

## Tools

From the command line in your [[fresh development environment|Development-Environment]], execute the following to download the most recent set of tools:

```
$ git clone https://github.com/RangeNetworks/dev.git
```

Before proceeding, these tools require that you are using a modern version of Git (>1.8.2). Check now if you are:

```
$ git --version
git version 1.9.1
```

## Components

This development scripts assume that you have SSH keys set up for GitHub. If you do not, please [[follow these instructions|https://help.github.com/articles/generating-ssh-keys]] to set them up before proceeding.

Now, to download all of the components simply run the clone script. 

```
$ cd dev
$ ./clone.sh
```

### &#10144; Next: [[Building|Building]]