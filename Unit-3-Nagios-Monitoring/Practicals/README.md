# Unit III – Nagios Practical Exercises

This page follows practical experiments 7–10 in the supplied INT333 syllabus.

## Practical 7 – Install and Configure Nagios Core

**Aim:** Install Nagios Core on CentOS/Ubuntu and configure basic host and service monitoring.

Suggested workflow:

1. Prepare a supported Linux VM.
2. Install Nagios Core using a package or source-based method suitable for the OS.
3. Install and configure Nagios plugins.
4. Configure the web server and authenticated web interface.
5. Add a lab host and a basic service check.
6. Validate configuration and confirm status in the interface.

## Practical 8 – Create Custom Nagios Plugins

**Aim:** Write and integrate a basic Bash or Python plugin.

Example Bash plugin that checks whether a supplied local file exists:

```bash
#!/usr/bin/env bash
FILE_PATH="$1"

if [[ -z "$FILE_PATH" ]]; then
  echo "UNKNOWN - usage: check_file.sh /path/to/file"
  exit 3
fi

if [[ -f "$FILE_PATH" ]]; then
  echo "OK - file exists: $FILE_PATH"
  exit 0
else
  echo "CRITICAL - file missing: $FILE_PATH"
  exit 2
fi
```

Make it executable and test it locally before registering it with Nagios:

```bash
chmod +x check_file.sh
./check_file.sh /etc/hosts
```

A Nagios plugin must return the appropriate exit code and a concise status message. Use only in the lab.

## Practical 9 – Monitor a Web Server with Nagios

**Aim:** Monitor Apache/Nginx status, services, and logs.

1. Install a web server on a lab host.
2. Deploy a simple page.
3. Confirm the page is reachable from the monitoring node.
4. Configure an HTTP service check.
5. Confirm an OK result.
6. Stop the web server in the lab and observe the alert.
7. Restart the service and verify recovery.

## Practical 10 – Use Nagios Web Interface

**Aim:** Manage hosts, services, comments, and alerts using the web interface.

1. Open the authenticated Nagios interface.
2. Inspect host and service status.
3. Open a service detail page and review check output.
4. Add a comment to a lab host or service.
5. Schedule downtime for a planned lab maintenance window.
6. Review alerts and event information.
7. Remove test comments or downtime after the exercise.

## Practical record

Record the aim, OS/version, installation method, configuration changes, plugin command and output, screenshots, result, and security precautions.
