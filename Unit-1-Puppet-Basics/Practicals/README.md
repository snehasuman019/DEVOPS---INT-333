# Unit I – Practical Exercises

These exercises align with the first six experiments in the supplied INT333 practical list. The syllabus text is reproduced in [SYLLABUS.md](../../SYLLABUS.md); this page gives a suggested sequence for carrying them out.

## Practical 1 – Install and Configure Virtualization Platform

**Syllabus task:** Download and set up Oracle VirtualBox. Import Puppet and Ansible learning VMs.

Suggested checklist:

1. Install Oracle VirtualBox from its official website.
2. Obtain the learning VM image supplied or approved by your instructor.
3. Import the VM appliance into VirtualBox.
4. Configure CPU, memory, storage, and network settings appropriate to the host computer.
5. Start the VM and confirm that you can log in.
6. Record the guest OS version and network configuration.

**Evidence to record:** VirtualBox VM list, running VM, guest OS release, and successful login.

## Practical 2 – Puppet Installation and Initial Setup

**Syllabus task:** Install Puppet on a virtual machine and perform basic configuration tasks.

Suggested checklist:

1. Identify the guest OS and version.
2. Follow the official Puppet installation instructions for that OS.
3. Verify `puppet --version`.
4. Verify Facter if installed.
5. Create a lab working directory.
6. Record installation output and any issues.

See [Installation.md](../Installation.md).

## Practical 3 – Develop and Apply Puppet Manifests

**Syllabus task:** Create and apply basic Puppet manifests to manage system resources.

Create `first.pp`:

```puppet
file { '/tmp/int333-first-manifest.txt':
  ensure  => file,
  content => "My first INT333 Puppet manifest\n",
}
```

Validate and apply:

```bash
puppet parser validate first.pp
sudo puppet apply first.pp
cat /tmp/int333-first-manifest.txt
```

Expected result: the file exists and contains the specified text.

## Practical 4 – Puppet Module Creation and Deployment

**Syllabus task:** Design custom Puppet modules and deploy them in a simulated environment.

This experiment is also connected to Unit II, where modules are studied in more depth. For now, review the standard module layout and discuss how reusable code can be organized.

## Practical 5 – Setup Puppet Master-Agent Architecture

**Syllabus task:** Configure Puppet Master and Agent, and test communication and certificate exchange.

This exercise requires at least a server VM and an agent VM. Use the official documentation for the selected Puppet version. Verify hostnames, network connectivity, certificate requests, and the approved certificate before testing an agent run.

## Practical 6 – Dynamic Resource Management Using Puppet

**Syllabus task:** Use facts and templates in Puppet to manage dynamic configurations.

This exercise builds on Facter and templates introduced in Unit I. Use a lab manifest that reads a system fact and renders a configuration file. Record the input fact and the generated output.

---

## Practical record template

For each experiment, record:

- **Experiment number and title**
- **Aim**
- **Requirements / software**
- **Theory**
- **Procedure**
- **Commands and configuration**
- **Screenshots / output**
- **Result**
- **Learning / observations**
- **Precautions**

