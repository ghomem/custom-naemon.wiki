[TOC]

# Accessing the system

The web interface of the Naemon monitoring system is only used for reviewing and refreshing the status of the systems and acknowledging alerts.

The remaining operations are done using the command line inside an SSH session:

```
ssh sysmon.domain.com
```

# Pre-conditions for hosts to be monitorable

For a host to be monitorable it needs to include in its node declaration:

* an `ssh_ip_whitelist` variable that includes `$::sysmon_ip`
* `include passwd_sysmon`

# Adding a host

In order to add a host to the monitoring system the following needs to be executed:

```bash
sysmon-cli add-host <host_name> [--address <fqdn_or_ip>] [--template <template_name>]
```

The argument to ``--address`` can be an FQDN or an IP. Both the `--address` and the `--templates` arguments are optional. If no `--address` is passed the hostname is will be used as the address. Currently we maintain a multi-service template, called `instance`, that packages a set of services that are needed for most monitored hosts. Aside from particular situations `--template instance` should be used. The typical use of this command is:

```bash
sysmon-cli add-host XXX.domain.com --template instance
```

# Removing a host

In order to remove a host from the monitoring system the following needs to be executed:

```bash
sysmon-cli remove-host <host_name>
sudo su - naemon -c 'ssh-keygen -R <host_name> -f /home/naemon/.ssh/known_hosts_22'
```

# Listing the monitored hosts

In order to list the currently monitored via command line we need to execute:

```bash
sysmon-cli list-hosts
```

# Adding a set of services to a host

As mentioned before, we currently we maintain a multi-service template that packages a set of services that are needed for every host. This template is called `instance`. In case it hasn't been added during the creation of the host it can be added to an existing monitored host by executing:

```bash
sysmon-cli add-template <host_name> --template instance
```

Currently this is the only relevant multi-service template.

# Adding a single service to a host

In order to add a single service to an existing host, run the following command:

```bash
sysmon-cli add-service <host_name> --service <service_template> [--description "service description"]
```

The available services can be checked by running the following command:
```bash
sysmon-cli list-available-services [--details]
```

The --details flag is optional. If passed, the output will include all customizable variables for each service.

# Listing the services assigned to a host

```bash
sysmon-cli list-host-services <host_name>
```

# Modifying a service assigned to a host

In order to modify the service of a host you can run the following command:

```bash
sysmon-cli modify-service <host_name> --service <service_name>
```
This command is interactive. It will show the available customizable Variables and then prompt for the variable that you desire to change, and finally for the value. When you are done with de modifications you may type ´exit´

*Example:*

```bash
sysmon-cli modify-service rhel9-node --service check_ssh_bandwidth
Available custom variables:
__INTERFACE
__WARNING_THRESHOLD
__CRITICAL_THRESHOLD
service_description
When you are done, please type Exit.
Enter the custom variable to modify: __INTERFACE
Enter the value for __INTERFACE: eth0
Enter the custom variable to modify: __WARNING_THRESHOLD
Enter the value for __WARNING_THRESHOLD: 43
Enter the custom variable to modify: __CRITICAL_THRESHOLD
Enter the value for __CRITICAL_THRESHOLD: 67
Enter the custom variable to modify: exit
Service modified successfully.
```

# Removing a service from a host

```bash
sysmon-cli remove-service <host_name> --service <service_name>
```
If there are 2 services with the same name, the program will interactively ask which service to remove.

*Example:*

```bash
sysmon-cli remove-service rhel9-node --service check_https
2 services found for host rhel9-node with use check_https:
1. rhel9-node/HTTPS example.com
2. rhel9-node/SSH HTTPS ubuntu.com
Type the number of the service you wish to remove or 'all' to delete all services: 2
object_type          shortname            filename            
--------------------------------------------------------------------------------
service              rhel9-node/SSH HTTPS ubuntu.com /etc/naemon/okconfig/hosts/default/rhel9-node-instance.cfg
----------1 objects matches search condition------------------------------------
Delete these 1 objects ? (y/N) y
rhel9-node/SSH HTTPS ubuntu.com deleted.
1 objects deleted
Service 'rhel9-node/SSH HTTPS ubuntu.com' has been successfully removed.
```