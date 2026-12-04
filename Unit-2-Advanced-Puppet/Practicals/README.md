# Unit II – Advanced Puppet Practicals

These activities extend the Puppet exercises in the supplied INT333 practical syllabus. The formal practical list places custom module creation in experiment 4, Master–Agent setup in experiment 5, and dynamic resource management in experiment 6.

## Lab A – Manage a package and service

**Aim:** Ensure Nginx is installed and running.

Create `webserver.pp`:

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

Validate and apply in a disposable Linux VM:

```bash
puppet parser validate webserver.pp
puppet apply --noop webserver.pp
sudo puppet apply webserver.pp
```

Verify using the service manager for your distribution, for example `systemctl status nginx`.

## Lab B – Create a basic module

1. Create a module directory named `webserver`.
2. Add `manifests/init.pp`.
3. Define a class that installs and starts the web-server package.
4. Add an example manifest that includes the class.
5. Apply it in an isolated VM and record the result.

Suggested structure:

```text
webserver/
└── manifests/
    └── init.pp
```

## Lab C – Dynamic configuration with facts

1. Run `facter os` and `facter hostname`.
2. Identify a fact that should influence a configuration value.
3. Write a manifest that uses the fact.
4. Apply it in a lab VM.
5. Inspect the generated configuration and record the fact value used.

## Lab D – Agent and Server trust

Use two lab VMs. Configure hostnames and network access, submit an agent certificate request, verify its identity on the server, and approve it only after verification. Run the agent and record the catalog application result.

Do not expose private keys, signed certificates, or sensitive node data in this repository.

## Record format

For each practical, document the aim, requirements, theory, procedure, commands, screenshots, output, result, and precautions.
