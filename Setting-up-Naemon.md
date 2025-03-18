# Configuration

These instructions are meant to be followed on a freshly installed Ubuntu 22.04 machine that was joined to Puppet following the instructions [here](https://github.com/ghomem/puppet_infrastructure/wiki/Node-Configuration).

After the machine is successfully joined to the puppet master, modify the node declaration to look like this:

```puppet
node 'sysmon' {

  $ssh_ip_whitelist = [ 'x.x.x.x', 'y.y.y.y' ] #Add here the Ips for ssh whitelisting

  class {'puppet_infrastructure::node_base':
    ssh_strict => true,
    ssh_acl    => $ssh_ip_whitelist,
  }

  include passwd_common
  include passwd_sysmon
  include sysmon_web_users

  # syntax highlighting for nagios-like systems
  package { 'vim-icinga2': ensure => present }

  $others_config = [ { 'location' => '/pnp4nagios',
                       'proxy'    => 'http://localhost:8080' } ]

  class { 'puppet_infrastructure::nginx_frontend':
    domain                        => "${clientcert}.domain.com",
    frontend_sslprefix            => 'star.domain.com',
    backend_hosts_and_ports       => ['127.0.0.1:8080', ],
    backend_protocol              => 'http',
    domain_backend_pass_suffix    => 'thruk',
    www_fix_redirect              => true,
    redirect_default              => false,
    decorate_naked                => false,
    domain_backend_set_headers    => [ 'X-Real-IP $remote_addr', 'X-Forwarded-For $proxy_add_x_forwarded_for', 'Host $host' ],
    proxy_locations_others_config => $others_config,
    letsencrypt_certificate       => true,
  }

  $http_ip_whitelist = ['x.x.x.x', 'y.y.y.y'] #Add here the Ips for web access whitelisting

  $http_ip_whitelist.each |$ip| {
    firewall { "101 accept http  from ${ip}": proto => 'tcp', dport => 80,  action => 'accept', source => $ip, }
    firewall { "100 accept https from ${ip}": proto => 'tcp', dport => 443, action => 'accept', source => $ip, }
  }

}
```

while making sure that you have at /home/deployment/nodes/passwd/sysmon.pp with the following content:

```puppet
class passwd_sysmon (
  # the sysmon user necessary for remote monitoring
  # is part of group adm because it needs to inspect log files
  Array $extra_groups = ['adm']
) {

  # IMPORTANT: naemon group needs to be the first on the list
  puppet_infrastructure::user { 'naemon': myname => $::naemon_cname, myhash => $::naemon_pwd_hash, mykey => $::naemon_ssh_key, mygrouplist => flatten([ ['naemon'], $extra_groups ]) }

  # along with permission for launching puppet runs
  $localdir = lookup('filesystem::localdir')
  sudo::conf { 'naemon':
  priority => 10,
  content  => "naemon ALL=NOPASSWD:${localdir}/bin/nagios-puppet.sh",
  }

  # and an ACL to execute perl (but not as sudo)
  posix_acl { '/usr/bin/perl':
  action     => set,
  permission => [ 'user:naemon:rwx', ],
  provider   => posixacl,
  require    => [ User[ 'naemon' ] ],
  recursive  => false,
  }

}

# web users for sysmon
class sysmon_web_users {

  file { '/etc/naemon/conf.d/contacts/':
    ensure => 'directory',
    mode   => '0775',
    owner  => 'naemon',
    group  => 'naemon',
  }

  # admin users
  puppet_infrastructure::user_sysmon { 'salatiel': myname => $::salatiel_cname, myhash => $::salatiel_pwd_hash, myemail => $::salatiel_email, mygrouplist => 'admins' }
  puppet_infrastructure::user_sysmon { 'gustavo':  myname => $::gustavo_cname, myhash => $::gustavo_pwd_hash, myemail => $::gustavo_email, mygrouplist => 'admins' }
  # [...]
}
```

**IMPORTANT:** do not execute the puppet agent - that will be done automatically in the following instructions.

Then you just have to follow these steps:

1. Run the following commands:

```
wget https://raw.githubusercontent.com/ghomem/custom-naemon/master/utils/install_naemon.sh
sudo bash install_naemon.sh sysmon.domain.com "Slack Channel Token Here"
```

2. Copy the middle part of the key printed by the script and add it to the naemon user via Hashman on the puppet master

```bash
# Copy the middle part of the public key and, in the puppet master, run the following command
sudo /opt/puppet-infrastructure/bin/pp_auth.sh setpubkey naemon '<middle-part-of-the-public-key>'
```

3. You may now run the puppet on the sysmon node to ensure that everything is alright

```bash
sudo puppet agent -t
```

After these instructions are followed, you can proceed to the instructions in [this page](https://gitlab.meaningfuldata.eu/operations/it-activities/-/wikis/Using%20Naemon) so that hosts and services can be added.

**Note:** the second argument of the install_naemon.sh command is the unique part of the Slack webhook URL that we use for notifications.

# Adding vim syntax highlighting

In order to enable vim syntax highlighting please edit `/usr/share/icinga2/vim/ftdetect/icinga2.vim` and add the following line:
```
au BufNewFile,BufRead /etc/naemon/*.cfg set filetype=icinga2
```

# Updating naemon definitions

To update the naemon definitions you can run the following command:

```bash
sudo /opt/sysmon-utils/update-config.sh
```