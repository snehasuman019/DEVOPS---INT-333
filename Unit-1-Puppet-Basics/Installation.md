# Puppet Installation – Unit I

> **Lab note:** Puppet installation commands vary by operating system and Puppet release. Confirm your Linux distribution and version, then follow the current official Puppet installation instructions for that platform. This guide gives the preparation and verification workflow; do not copy repository setup commands from a different distribution.

## 1. Lab requirements

- A Linux virtual machine (Ubuntu/Debian or a supported RHEL-family distribution).
- Administrator privileges (`sudo`).
- Internet connectivity for package installation, if needed.
- A VM snapshot or backup before making system changes.

The course practicals also ask students to set up Oracle VirtualBox and import Puppet and Ansible learning VMs.

## 2. Identify the operating system

Run:

```bash
cat /etc/os-release
uname -r
```

Record the distribution name, release, and architecture before selecting installation instructions.

## 3. Prepare the machine

Update the package metadata using the package manager for your distribution.

Ubuntu/Debian:

```bash
sudo apt-get update
```

RHEL-family systems:

```bash
sudo dnf makecache
```

Use the package manager supported by the specific release. Older RHEL-family systems may use `yum`.

## 4. Choose the lab mode

### Option A – Standalone development

Use standalone Puppet to develop and test manifests locally with `puppet apply`. This is suitable for first exercises and does not require a separate Puppet Server.

### Option B – Server and agent

Use a Puppet Server and one or more Puppet Agents when practicing the centralized architecture and certificate exchange. Ensure name resolution, network connectivity, time synchronization, and firewall rules are configured for the lab.

## 5. Install Puppet

Use the official Puppet platform-specific installation guide to configure the correct package repository and install the appropriate Puppet package(s).

Official documentation: https://www.puppet.com/docs

After installation, verify that the Puppet command is available:

```bash
puppet --version
puppet help
```

If Facter is installed separately or exposed as a separate command, verify it:

```bash
facter --version
facter os
```

## 6. First isolated manifest

Create a working directory:

```bash
mkdir -p ~/puppet-lab
cd ~/puppet-lab
```

Create `hello.pp`:

```puppet
file { '/tmp/puppet-unit1.txt':
  ensure  => file,
  content => "Hello from Puppet Unit I\n",
}
```

Review the manifest before applying it. Where supported by the installed Puppet version, use a no-op run to preview changes:

```bash
puppet apply --noop hello.pp
```

Apply it:

```bash
sudo puppet apply hello.pp
```

Verify the result:

```bash
cat /tmp/puppet-unit1.txt
```

Expected content:

```text
Hello from Puppet Unit I
```

## 7. Troubleshooting checklist

- Confirm that the package repository matches the OS release.
- Check `puppet --version` and the command path.
- Run commands with appropriate privileges.
- Check file paths and manifest syntax.
- Read the full error message before changing configuration.
- In a server-agent lab, verify hostname resolution, connectivity, time, and certificate status.

## 8. Clean up

Remove the sample file when the exercise is complete:

```bash
sudo rm -f /tmp/puppet-unit1.txt
```

## References

- Puppet documentation: https://www.puppet.com/docs
- Course practical 1: Install and configure VirtualBox; import Puppet and Ansible learning VMs.
- Course practical 2: Install Puppet on a VM and perform basic configuration tasks.
