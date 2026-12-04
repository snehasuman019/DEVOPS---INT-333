# Nagios Core – Installation and Configuration Lab

> **Important:** Nagios installation commands and paths depend on Linux distribution, release, and installation method. Use the current official Nagios Core documentation for your exact OS. This guide describes a safe workflow rather than assuming one set of commands works on every system.

## 1. Prepare the lab

- Use a disposable Ubuntu or CentOS/RHEL-family VM.
- Update the VM and take a snapshot.
- Confirm OS release: `cat /etc/os-release`.
- Ensure you have administrative access.
- Decide whether to install from distribution packages or official source.

## 2. Choose an installation method

### Method A – Package manager

The syllabus mentions `apt-get`/`dpkg` and `yum`/`rpm`.

- Debian/Ubuntu use APT and DEB packages.
- RHEL-family distributions use DNF/YUM and RPM packages.

Check package availability and version in the configured repositories before installation. Package names and included components differ.

### Method B – Compile from source

General workflow:

1. Install compiler and required development libraries.
2. Download a verified Nagios Core source release from the official project.
3. Verify the downloaded archive according to the release's published checksums/signatures.
4. Extract the source.
5. Configure build options.
6. Compile and install.
7. Install or configure plugins.
8. Configure the web server and CGI integration.
9. Validate the Nagios configuration.
10. Start services and confirm the web interface is protected.

Do not run copied shell scripts from unknown websites as root.

## 3. Validate configuration

Before restarting or reloading Nagios, use the configuration verification command documented for the installed version and path. Resolve every reported error first.

## 4. Configure a web-server check

A basic HTTP check should verify that the monitored endpoint responds as expected. The check can include:

- Target hostname or IP.
- Port (commonly 80 for HTTP or 443 for HTTPS).
- URL path.
- Expected response.
- Timeout threshold.

Use an installed HTTP plugin and verify its arguments with its help output.

## 5. Web interface

After the web server and Nagios interface are configured:

1. Open the Nagios interface from an authorized browser.
2. Authenticate using the configured account.
3. Open host and service status pages.
4. Inspect check output.
5. Review events and alerts.
6. Practice comments and scheduled downtime in the lab.

## 6. Security and cleanup

- Do not expose the Nagios interface publicly without appropriate security controls.
- Use strong authentication and limit access by network.
- Do not commit passwords or private credentials.
- Avoid monitoring production targets without authorization.
- Stop and remove lab resources when the exercise is complete.

## References

- Nagios Core documentation: https://www.nagios.org/documentation/
- Nagios Plugins: https://www.nagios-plugins.org/
