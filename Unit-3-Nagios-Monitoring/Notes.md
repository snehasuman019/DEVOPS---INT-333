# Unit III – Nagios Monitoring

This unit follows the INT333 syllabus: continuous monitoring concepts; Nagios features, architecture, plugins, soft and hard states; installation through package managers or source; prerequisites; web-server setup; command-line interfaces; web-server monitoring; web-interface management; and deployment of a simple web application.

## 1. Continuous Monitoring

Continuous monitoring is the ongoing observation of systems, infrastructure, applications, and services to determine whether they are available and operating within expected conditions.

### Importance

- Detects service failures and performance issues.
- Helps administrators respond before issues affect more users.
- Provides visibility into infrastructure health.
- Supports availability and reliability objectives.
- Helps identify recurring failures and capacity problems.

### Benefits

- Faster incident detection.
- Reduced manual checking.
- Historical status and performance information.
- Better operational decision-making.
- Improved service reliability.

## 2. Introduction to Nagios

Nagios Core is an open-source monitoring system used to monitor hosts and services. It runs checks through plugins and records status changes. Administrators can view status through its web interface and configure notifications.

### Features

- Host and service monitoring.
- Plugin-based checks.
- Status tracking and alerting.
- Web interface for viewing monitoring information.
- Support for custom plugins.
- Monitoring of network services and host resources.

## 3. Nagios Architecture

Main components:

| Component | Purpose |
|---|---|
| Nagios Core | Monitoring engine and scheduler |
| Hosts | Devices or systems being monitored |
| Services | Specific checks associated with hosts |
| Plugins | Executable checks that return status and output |
| Configuration files | Define hosts, services, commands, contacts, and periods |
| Web interface | Displays host and service status and allows authorized management |
| Notification mechanism | Sends alerts based on configured rules |

Conceptual flow:

```text
Nagios Core
    |
    +---- schedules checks
    |
    v
Nagios Plugins ----> Host / Service checks
    |
    v
Plugin result (status + text)
    |
    v
Nagios Core updates state
    |
    +----> Web Interface
    |
    +----> Notifications
```

## 4. Nagios Plugins

Plugins perform the actual checks. They return a status code and a short text message.

The standard plugin return codes are:

| Exit code | State | Meaning |
|---:|---|---|
| 0 | OK | Check succeeded |
| 1 | WARNING | Check succeeded but a warning threshold was reached |
| 2 | CRITICAL | Check failed or a critical threshold was reached |
| 3 | UNKNOWN | The check could not determine a valid state |

Examples of common checks include HTTP availability, disk usage, CPU load, ping response, and process status.

## 5. Soft and Hard States

Nagios uses soft and hard states to avoid treating every temporary check failure as an immediately confirmed problem.

- **Soft state:** A check has changed state, but the configured retry process has not yet confirmed it.
- **Hard state:** The state change has been confirmed according to the configured check and retry behavior.

The retry count and check intervals affect when a state becomes hard. Exact behavior depends on host/service settings.

## 6. Installation Approaches

The syllabus includes package-manager installation and compiling from source.

### Package managers

- Debian/Ubuntu: package tools such as `apt-get` and `dpkg`.
- RHEL-family systems: package tools such as `yum`, `dnf`, and `rpm`.

Package availability and package names vary by distribution and release. Follow the current Nagios Core installation documentation for the exact platform.

### Source installation

A source-based installation generally involves:

1. Installing compiler and required development dependencies.
2. Downloading the official source release.
3. Extracting the source archive.
4. Configuring the build.
5. Compiling the software.
6. Installing the required components.
7. Configuring the web server and CGI access.
8. Validating the Nagios configuration.
9. Starting and enabling required services.

Use the official documentation for commands matching your selected operating system and Nagios release.

## 7. Prerequisites and Web Server

A Nagios Core lab commonly requires:

- A supported Linux distribution.
- Administrative privileges.
- Compiler and development packages for source installation.
- A web server and required CGI/runtime support for the web interface.
- Nagios Core and plugins.
- Correct permissions and service configuration.

The web server provides access to the Nagios interface. Protect the interface with authentication and restrict access to trusted networks.

## 8. Command-Line Interfaces

Useful operational tasks include:

- Checking the installed version.
- Validating configuration before reload or restart.
- Starting, stopping, and checking service status.
- Inspecting logs.
- Running plugin checks manually.

Commands and paths vary between distributions and installation methods. Consult the service unit and configuration paths installed on your system.

## 9. Monitoring Web Servers

A web-server monitoring configuration commonly checks:

- Whether the host is reachable.
- Whether the HTTP or HTTPS endpoint responds.
- Whether the expected response code is returned.
- Whether a particular page or text is present.
- Whether the service remains within defined response-time thresholds.

Nagios does not automatically infer every application requirement. Administrators choose suitable plugins and thresholds.

## 10. Nagios Web Interface

The built-in interface allows authorized users to:

- View host and service status.
- Inspect check output and status information.
- View alerts and event history.
- Schedule downtime for planned maintenance.
- Add comments to hosts and services.
- Review monitoring information.

Only authorized administrators should be allowed to issue commands or modify monitoring state.

## 11. Deploying a Simple Web Application

A typical learning workflow:

1. Install a web server on a lab host.
2. Deploy a simple static page.
3. Verify the page locally and from the monitoring server.
4. Configure a Nagios host and HTTP service check.
5. Run the check and confirm the OK state.
6. Stop the web server in the lab and observe the state change.
7. Restart it and observe recovery.

Perform failure simulations only in a disposable lab.

## 12. Quick Revision Questions

1. Define continuous monitoring and explain its benefits.
2. Explain Nagios Core architecture.
3. What is a Nagios plugin?
4. Explain the four plugin return codes.
5. Differentiate soft state and hard state.
6. What prerequisites are required for Nagios installation?
7. How can Nagios monitor an HTTP service?
8. What can an administrator do from the Nagios web interface?
9. What is scheduled downtime?
10. Why should the monitoring interface be secured?

**Next:** [Nagios practicals](Practicals/README.md) · [Installation and configuration lab](Installation-and-Configuration.md)
