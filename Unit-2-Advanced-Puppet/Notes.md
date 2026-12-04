# Unit II – Advanced Puppet

This unit follows the supplied INT333 syllabus. It covers Puppet configuration, package management, modules, web-server monitoring, load-balancing clusters, scaling, agent–master connectivity, dynamic configuration, extensions, classes, functions, CLI usage, `puppet apply`, and manifests.

## 1. Puppet Configuration

Puppet configuration controls how Puppet Server and Puppet Agent behave. Configuration settings are stored in Puppet configuration files, commonly `puppet.conf`. The exact location and available settings depend on the installation and platform.

Common configuration areas include:

- Server identity and environment.
- Agent run interval and server endpoint.
- Certificate and SSL settings.
- Module paths and environment paths.
- Logging and reporting.
- Resource and catalog behavior.

Useful commands:

```bash
puppet config print config
puppet config print server
puppet config print environment
puppet config print --section agent
```

Use `puppet config --help` to confirm supported options for your version.

## 2. Managing Packages in Puppet

Puppet uses the `package` resource type to manage software packages. The package provider is usually selected automatically based on the operating system, but can be specified when needed.

Example – ensure Nginx is installed:

```puppet
package { 'nginx':
  ensure => installed,
}
```

Ensure a particular version (only if that version is available from the configured package source):

```puppet
package { 'nginx':
  ensure => '1.24.0-1',
}
```

Remove a package:

```puppet
package { 'nginx':
  ensure => absent,
}
```

**Important properties**

| Property | Meaning |
|---|---|
| `ensure` | Desired package state or version |
| `name` | Package name |
| `provider` | Package-management backend, when explicitly required |
| `source` | Package source for providers that support it |

Package names and version formats differ between distributions.

## 3. Puppet Modules

A module is a reusable, self-contained way to organize Puppet code and supporting files. Modules make configurations easier to maintain and share.

Typical module layout:

```text
nginx/
├── manifests/
│   └── init.pp
├── files/
├── templates/
├── examples/
└── metadata.json
```

- `manifests/`: classes and defined resources.
- `files/`: static files distributed to nodes.
- `templates/`: dynamic configuration templates.
- `examples/`: sample manifests showing module use.
- `metadata.json`: module metadata and dependencies.

A simple class in `manifests/init.pp`:

```puppet
class nginx {
  package { 'nginx':
    ensure => installed,
  }

  service { 'nginx':
    ensure  => running,
    enable  => true,
    require => Package['nginx'],
  }
}
```

Include the class in a node's configuration:

```puppet
include nginx
```

## 4. Monitoring Web Servers with Puppet

Puppet is primarily a configuration-management tool, not a full monitoring system. It can help maintain the configuration of a web server and ensure that its package and service are in the desired state. A dedicated monitoring platform such as Nagios is used for continuous service checks and alerting.

Example:

```puppet
package { 'nginx':
  ensure => installed,
}

service { 'nginx':
  ensure  => running,
  enable  => true,
  require => Package['nginx'],
}
```

This ensures the package and service state; it does not replace HTTP availability monitoring.

## 5. Load-Balancing Clusters

A load balancer distributes incoming requests across multiple backend servers. Puppet can configure the load balancer and backend web servers consistently.

Conceptual architecture:

```text
              Users
                |
          Load Balancer
           /         \
      Web Server 1  Web Server 2
           |            |
        App copy     App copy
```

Puppet can manage:

- Load-balancer package and service.
- Backend server packages and configuration.
- Virtual-host and upstream configuration files.
- Service dependencies and file permissions.
- Environment-specific configuration.

The actual traffic distribution is performed by the load-balancing software, not by Puppet itself.

## 6. Scaling a Puppet Environment

Scaling means managing more nodes, environments, and configuration safely as infrastructure grows.

Good practices include:

1. Organize code into reusable modules.
2. Use environments to separate development, testing, and production code.
3. Keep data separate from reusable code where practical.
4. Use version control for manifests and modules.
5. Test changes before deploying them to many agents.
6. Monitor Puppet Server capacity and agent run behavior.
7. Avoid unnecessary catalog complexity.

## 7. Connecting Puppet Agent with Puppet Master

The agent-server workflow relies on network connectivity, correct hostnames, compatible versions, and certificate trust.

High-level steps:

1. Install the server component on the designated server.
2. Configure the server identity and name resolution.
3. Install the agent on a managed node.
4. Configure the agent to use the server's hostname.
5. Start an agent run to submit a certificate signing request.
6. Verify the node identity on the server.
7. Sign the certificate according to the lab's trust policy.
8. Run the agent again and verify catalog application.

Useful diagnostic commands (availability may vary by version):

```bash
puppet agent --test
puppet ssl --help
puppet config print server
```

Never sign an unknown certificate request. Confirm that the certificate request belongs to the intended lab node.

## 8. Making Configuration Dynamic

Dynamic configuration means adapting resources or rendered files to node-specific facts or external data.

Facter example:

```bash
facter os
facter hostname
```

A manifest can use facts to select values. Example concept:

```puppet
if $facts['os']['family'] == 'Debian' {
  package { 'nginx':
    ensure => installed,
  }
} else {
  package { 'nginx':
    ensure => installed,
  }
}
```

The example uses the same package name for illustration; real platform-specific configuration may require different package names, paths, or service settings.

## 9. Extending Puppet

Puppet can be extended through reusable modules, custom resource types/providers, functions, and integrations. Extensions should be version-compatible, tested, documented, and obtained from trusted sources.

Before adding an extension:

- Check compatibility with the Puppet version.
- Review its source and maintenance status.
- Test it in an isolated environment.
- Pin versions where appropriate.
- Avoid executing untrusted code.

## 10. Puppet Classes and Functions

### Classes

A class groups related resources into a reusable configuration unit.

```puppet
class webserver {
  package { 'nginx':
    ensure => installed,
  }

  service { 'nginx':
    ensure  => running,
    enable  => true,
    require => Package['nginx'],
  }
}

include webserver
```

### Functions

Functions perform operations during catalog compilation and can return values or help transform data. Built-in functions are provided by Puppet; custom functions can be added through supported Puppet development mechanisms.

A custom function should be used only when existing language features or built-in functions are insufficient. Follow the API and language requirements for the installed Puppet version.

## 11. Puppet Command Line

Common commands:

```bash
puppet --version
puppet help
puppet help apply
puppet config print
puppet parser validate site.pp
puppet apply site.pp
puppet agent --test
```

## 12. Managing Resources with puppet apply

`puppet apply` compiles and applies a manifest locally. It is useful for standalone systems, development, and testing without a central server.

Example:

```puppet
file { '/tmp/unit2-demo.txt':
  ensure  => file,
  content => "Puppet apply managed this file\n",
}
```

Validate and apply:

```bash
puppet parser validate unit2.pp
puppet apply --noop unit2.pp
sudo puppet apply unit2.pp
cat /tmp/unit2-demo.txt
```

## 13. Puppet Manifests – key concepts

- A manifest is a file containing Puppet code, commonly with a `.pp` extension.
- Resources declare the desired state of managed objects.
- Resource types include `file`, `package`, `service`, `user`, and others.
- Resource attributes describe the desired properties.
- Relationships such as `require`, `before`, `notify`, and `subscribe` control ordering and refresh behavior.

Example resource relationship:

```puppet
package { 'nginx':
  ensure => installed,
}

service { 'nginx':
  ensure  => running,
  enable  => true,
  require => Package['nginx'],
}
```

## 14. Quick Revision Questions

1. What is a Puppet module? Explain its directory structure.
2. How does Puppet manage software packages?
3. Differentiate Puppet configuration management from continuous monitoring.
4. What is the role of a load balancer in a cluster?
5. Explain the agent–server certificate exchange process.
6. How can Facter support dynamic configuration?
7. What is a Puppet class?
8. What is the purpose of `puppet apply`?
9. Explain resource relationships in a manifest.
10. List practices for scaling a Puppet environment.

**Next:** [Practical Exercises](Practicals/README.md)
