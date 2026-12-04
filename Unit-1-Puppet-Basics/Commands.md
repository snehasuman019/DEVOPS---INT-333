# Puppet Commands – Unit I

Commands can differ slightly by Puppet and Facter version. Run `puppet help` or `puppet <subcommand> --help` to check the syntax supported by your installation.

## Version and help

```bash
puppet --version
puppet help
puppet help apply
facter --version
```

## Facter

```bash
facter
facter os
facter hostname
```

## Validate a manifest

```bash
puppet parser validate hello.pp
```

A successful validation normally produces no output. If an error is reported, correct the manifest before applying it.

## Apply a manifest locally

```bash
puppet apply hello.pp
```

Preview changes without applying them (where supported):

```bash
puppet apply --noop hello.pp
```

## Check Puppet Agent service

Service names and service-manager behavior depend on the operating system and package.

On systemd-based Linux:

```bash
sudo systemctl status puppet
sudo systemctl start puppet
sudo systemctl enable puppet
```

## Useful Linux lab commands

```bash
cat /etc/os-release
hostname
ip address
ping <server-hostname>
```

Replace `<server-hostname>` with the actual hostname or address of your lab server.

## Safety reminders

- Use a lab VM, not a production server, for initial exercises.
- Review manifests before applying them.
- Use `--noop` where available to preview changes.
- Do not expose private keys or certificate material in public repositories.
- Verify service names and command options for the installed Puppet release.
