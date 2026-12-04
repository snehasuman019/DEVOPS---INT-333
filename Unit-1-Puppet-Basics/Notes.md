# Unit I – Puppet Basics

This unit follows **Unit I: Puppet Basics** in the INT333 course syllabus. It covers configuration management, push and pull models, Puppet and its purpose, Puppet components and architecture, Master-side concepts (manifests, templates, files and Certificate Authority), client-side concepts (agent and Facter), installation, and development in isolation.

## 1. Configuration Management System

### 1.1 What is configuration management?

Configuration management is the practice of defining, maintaining, and controlling the desired configuration of computer systems. It helps ensure that servers and other infrastructure components remain consistent across environments.

A configuration may include:

- Installed packages and their versions.
- Services that must be running or stopped.
- Users, groups, and permissions.
- Configuration files and their contents.
- Directories, files, and ownership.
- System settings required by an application.

**Example:** Suppose an application requires Nginx to be installed, a configuration file to be present, and the Nginx service to be running. Instead of manually repeating these steps on every server, a configuration-management tool can describe the desired state and apply it consistently.

### 1.2 Why is configuration management needed?

1. **Consistency:** Helps maintain the same configuration across multiple machines.
2. **Automation:** Reduces repetitive manual administration.
3. **Reliability:** Reduces errors caused by inconsistent manual changes.
4. **Scalability:** Makes it easier to manage a growing number of servers.
5. **Repeatability:** Allows configurations to be applied again when required.
6. **Documentation:** Configuration definitions describe how systems are expected to be configured.
7. **Drift reduction:** Helps detect or correct differences between actual and desired configurations.

### 1.3 Desired state

The desired state is the configuration that an administrator wants a system to have.

For example:

- Package `nginx` should be installed.
- Service `nginx` should be running.
- File `/var/www/html/index.html` should exist.

A configuration-management tool compares the current system with the desired state and performs the required changes.

## 2. Push and Pull Configuration Models

Configuration-management systems commonly use push or pull approaches to deliver configuration.

### 2.1 Push model

In a push model, a central controller initiates communication and sends configuration or commands to managed machines.

**Flow:**

1. Administrator defines the configuration on the control system.
2. The controller connects to target machines.
3. It sends tasks or configuration instructions.
4. Target machines execute the instructions.
5. The controller receives execution results.

**Advantages**
- Centralized control over when changes are sent.
- Useful for executing tasks on demand.
- The controller can initiate a coordinated operation.

**Limitations**
- The controller must be able to reach target machines.
- Large fleets may require careful connection and concurrency management.
- Credentials and network access must be managed securely.

### 2.2 Pull model

In a pull model, managed machines periodically contact a central service or retrieve configuration from a defined source.

**Flow:**

1. Administrator stores the desired configuration centrally.
2. An agent on a managed machine contacts the central service.
3. The agent retrieves the configuration or catalog.
4. The agent applies the required changes locally.
5. The agent reports its status.

**Advantages**
- Managed machines initiate their configuration check-ins.
- Useful for maintaining a desired state over time.
- Agents can periodically correct configuration drift.

**Limitations**
- Changes may not be applied until the next check-in.
- Agent installation and connectivity are required.
- Central configuration services must be available.

### 2.3 Push vs Pull comparison

| Basis | Push | Pull |
|---|---|---|
| Initiator | Central controller | Managed node / agent |
| Direction | Controller sends tasks | Agent retrieves configuration |
| Execution | Often on demand | Often periodic or agent-triggered |
| Typical use | Remote task execution | Continuous desired-state management |
| Dependency | Controller connectivity to nodes | Agent connectivity to central source |

**Puppet context:** Puppet's common agent–server workflow is pull-oriented: the Puppet agent requests its catalog from the Puppet Server and applies it on the managed node.

## 3. Introduction to Puppet

### 3.1 What is Puppet?

Puppet is a configuration-management and automation tool used to define and maintain the desired state of infrastructure. Administrators describe resources and their desired properties in Puppet code, commonly called manifests.

Puppet can manage resources such as:

- Packages.
- Services.
- Files and directories.
- Users and groups.
- Scheduled tasks and other supported system resources.

### 3.2 Why Puppet?

- Automates repeatable server configuration.
- Helps maintain consistent environments.
- Uses declarative descriptions of desired state.
- Supports centralized management through a server and agents.
- Can detect and correct configuration differences during agent runs.
- Supports reusable organization through modules and classes (covered further in Unit II).

### 3.3 Declarative configuration

In a declarative approach, you describe **what the final state should be**, rather than writing every low-level step needed to reach it.

Example Puppet resource:

```puppet
package { 'nginx':
  ensure => installed,
}
```

This states that the Nginx package should be installed. Puppet determines whether an installation action is necessary.

## 4. Components of Puppet

The main components and terms introduced in this unit are:

| Component | Purpose |
|---|---|
| Puppet Server (historically called Puppet Master) | Central service that serves configuration catalogs to agents |
| Puppet Agent | Runs on a managed node, requests configuration, and applies the catalog |
| Manifest | File containing Puppet code and resource declarations |
| Template | Reusable file with dynamic values substituted when rendered |
| Files | Static files that Puppet can distribute and manage |
| Certificate Authority (CA) | Issues and manages certificates used to establish trusted agent-server communication |
| Facter | Collects system facts such as operating system, hostname, and IP-related information |

## 5. Puppet Architecture

Puppet commonly uses an agent-server architecture.

### 5.1 Puppet Server / Master

The Puppet Server is the central component responsible for serving catalogs to agents. In course material and older documentation, it is often called the Puppet Master.

Its responsibilities include:

- Receiving requests from Puppet agents.
- Using configuration data and manifests to compile a catalog.
- Returning the catalog to the requesting agent.
- Participating in certificate-based trust and communication.

### 5.2 Puppet Agent / Client

The Puppet Agent runs on a managed machine.

Its responsibilities include:

- Collecting local system facts.
- Contacting the Puppet Server.
- Requesting its configuration catalog.
- Applying the catalog locally.
- Reporting the run result.

### 5.3 Basic agent-server workflow

1. The administrator writes Puppet manifests and supporting configuration.
2. The Puppet agent starts on a managed node.
3. The agent collects facts using Facter.
4. The agent establishes trusted communication with the server using certificates.
5. The agent requests a catalog.
6. The server compiles and returns the catalog.
7. The agent applies the catalog to the local system.
8. The agent reports the result.

### 5.4 Architecture at a glance

```text
                 Administrator
                       |
                Puppet Manifests
                       |
                +---------------+
                | Puppet Server |
                |  (Master)     |
                +---------------+
                       ^
                       | Catalog request / response
                       | Certificate-based trust
              +--------+--------+
              |                 |
       +-------------+   +-------------+
       | Puppet Agent|   | Puppet Agent|
       | Managed VM  |   | Managed VM  |
       +-------------+   +-------------+
              |                 |
        Applies catalog    Applies catalog
              |                 |
        Managed system     Managed system
```

## 6. Puppet Master-side concepts

### 6.1 Manifest

A manifest is a file containing Puppet code. Manifests commonly use the `.pp` extension and declare the resources that Puppet should manage.

Example:

```puppet
file { '/tmp/puppet-demo.txt':
  ensure  => file,
  content => "Managed by Puppet\n",
}
```

This declaration describes a file that should exist at the specified path with the specified content.

### 6.2 Template

A template is a reusable text file containing placeholders or expressions that are filled with values when Puppet renders it.

Templates are useful when configuration files need dynamic values, such as a hostname, port, or environment-specific setting.

Conceptual example:

```text
server_name=<%= @hostname %>
```

The exact template language and syntax depend on the template type used by the Puppet version and workflow.

### 6.3 Files

Puppet can manage files and directories. It can ensure that a file exists, set ownership and permissions, and manage its content or source.

Example:

```puppet
file { '/tmp/puppet-lab':
  ensure => directory,
  mode   => '0755',
}
```

### 6.4 Certificate Authority (CA)

Puppet uses certificates to establish trusted communication between agents and the Puppet Server.

At a high level:

1. An agent contacts the server for the first time.
2. The agent submits a certificate signing request (CSR).
3. The CA verifies and signs the request according to the administrator's trust policy.
4. The agent and server use their certificates to authenticate communication.

Do not blindly sign unknown certificate requests. Verify the node identity before approving it.

## 7. Puppet Client-side concepts

### 7.1 Agent

The Puppet Agent is the software installed on each managed node. It periodically communicates with the Puppet Server and applies the catalog it receives.

### 7.2 Facter

Facter gathers facts about a system. Facts can include:

- Operating system and release.
- Hostname.
- IP addresses.
- Processor and memory information.
- Other platform and environment details.

Puppet can use facts to make configuration decisions. For example, a manifest can select a package name or configuration path based on the operating system.

Example command:

```bash
facter
```

To view one fact:

```bash
facter os
```

The exact available facts depend on the operating system and installed Facter version.

## 8. Installation of Puppet – preparation

The syllabus includes Puppet installation and development in isolation. The exact installation procedure depends on the guest operating system and Puppet release.

Before installing:

1. Prepare a Linux virtual machine or an approved lab VM.
2. Confirm the operating system and version.
3. Ensure the VM has network access if packages must be downloaded.
4. Check the current official Puppet installation instructions for that operating system.
5. Decide whether the lab will use standalone Puppet (`puppet apply`) or a server-agent setup.
6. Take a VM snapshot before major configuration changes.

Do not mix package commands from different Linux distributions. Ubuntu/Debian and RHEL-family systems use different package managers and repository setup procedures.

The detailed setup steps are maintained in [Installation.md](Installation.md).

## 9. Puppet Development in Isolation

Developing in isolation means testing Puppet code in a controlled environment instead of directly changing a production server.

A safe learning workflow:

1. Create a disposable virtual machine or lab environment.
2. Write a small manifest.
3. Validate the manifest syntax.
4. Preview changes where the installed Puppet version supports a no-op run.
5. Apply the manifest to the lab machine.
6. Verify the resulting files, packages, or services.
7. Re-run the manifest and observe whether Puppet reports any further changes.
8. Revert the VM snapshot or clean up the lab when finished.

**Why use isolation?**

- Prevents accidental changes to important systems.
- Makes experiments repeatable.
- Helps test manifests before wider deployment.
- Makes troubleshooting easier.

## 10. Important terms for revision

| Term | Meaning |
|---|---|
| Configuration management | Maintaining systems in a defined and consistent configuration |
| Desired state | The target configuration a system should have |
| Push model | A controller initiates sending configuration or tasks |
| Pull model | A managed node retrieves configuration from a central source |
| Puppet Manifest | A file containing Puppet resource declarations |
| Catalog | Compiled set of resources and desired states for a node |
| Puppet Agent | Client process that requests and applies a catalog |
| Puppet Server / Master | Central service that compiles and serves catalogs |
| Facter | Tool that collects system facts |
| Template | Reusable file rendered with dynamic values |
| CA | Certificate Authority used to establish trusted identities |

## 11. Unit I quick revision

- Configuration management maintains consistent system configurations.
- Push means the controller initiates delivery; pull means the managed node retrieves configuration.
- Puppet is a declarative configuration-management tool.
- Puppet commonly uses an agent-server architecture.
- Manifests contain Puppet code and resource declarations.
- Templates help generate files with dynamic values.
- Puppet can manage files and other system resources.
- The CA supports certificate-based trust between agents and the server.
- The Puppet Agent collects facts, requests a catalog, and applies it.
- Facter collects information about the managed system.
- Isolated development helps test configuration safely.

## 12. Practice questions

1. Define configuration management and explain why it is needed.
2. Differentiate between push and pull configuration models.
3. What is Puppet? Give four reasons for using it.
4. Explain the role of Puppet Server and Puppet Agent.
5. What is a Puppet manifest? Give a simple example.
6. Explain the purpose of templates and files in Puppet.
7. What is the role of the Certificate Authority?
8. What is Facter? Give examples of facts it can collect.
9. Describe the sequence of an agent-server catalog run.
10. Why should Puppet manifests be developed and tested in isolation?

---

**Next:** [Puppet Architecture](Architecture.md) · [Installation Preparation](Installation.md) · [Commands](Commands.md) · [Practical 1–3](Practicals/README.md)
