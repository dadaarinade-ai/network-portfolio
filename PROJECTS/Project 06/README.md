# Project 06: Linux Firewall Configuration and Traffic Control Using UFW

### 1. Project Overview

This project demonstrates the configuration, management, and testing of a Linux firewall using Uncomplicated Firewall (UFW) on Parrot OS.

The practical exercises focused on controlling incoming network traffic, restricting access by source IP address, validating firewall rules, and investigating firewall logs.

### 2. Lab Environment

Component| Details
Firewall system| Parrot OS
Firewall utility| UFW
Test machine| Metasploitable2
Parrot OS IP| 192.168.56.103
Metasploitable2 IP| 192.168.56.102
Network| 192.168.56.0/24
Virtualization| Oracle VirtualBox

### 3. Firewall Configuration

The firewall was configured with the following default policies:

- Incoming traffic: Denied
- Outgoing traffic: Allowed
- Routed traffic: Disabled

Configured Rules

|Port| Protocol| Action| Source|
|--|--|--|--|
|80| TCP| Allow| Anywhere|
|443| TCP| Allow| Anywhere|
|22| TCP| Allow| 192.168.56.0/24|
|8080| TCP| Deny| 192.168.56.0/24|

### 4. Practical Tests

Test 1: Allowed HTTP Traffic

A temporary Python HTTP server was started on port 80. Metasploitable2 successfully accessed the service on Parrot OS.

Result: Successful connection.

Test 2: Blocked Traffic

A temporary Python HTTP server was started on port 8080. The connection attempt from Metasploitable2 failed because the firewall denied traffic from the host-only network on that port.

Result: Connection blocked.

Test 3: Source IP Restriction

A temporary rule allowed TCP port 9090 only from 192.168.56.102. Metasploitable2 successfully connected to the HTTP server.

The temporary rule was subsequently removed.

Result: Source-based access control verified. Port 9090 is not part of the final firewall configuration.

### 5. Firewall Verification

Firewall behaviour was inspected using:

sudo ufw status verbose
sudo ufw status numbered
sudo ufw show raw

Packet counters confirmed accepted traffic on port 80 and dropped traffic on port 8080.

### 6. Firewall Logging

UFW logging was initially configured at low level and temporarily increased to medium for testing.

The rsyslog service was enabled to support traditional log-file collection.

Firewall events were inspected using:

sudo tail -n 20 /var/log/ufw.log

The logs contained UFW audit entries showing source IP, destination IP, protocol, destination port, and TCP SYN flags.

Logging was restored to low after testing.

### 7. Final Security Configuration

The final firewall configuration was verified:

- UFW active.
- Default incoming policy: deny.
- Default outgoing policy: allow.
- HTTP and HTTPS allowed.
- SSH restricted to the host-only network.
- Port 8080 denied from the host-only network.
- Temporary port 9090 test rule removed.
- UFW logging enabled at low level.

### 8. Skills Demonstrated

- Linux firewall administration.
- UFW rule configuration and management.
- TCP port access control.
- Source IP-based filtering.
- Firewall packet-counter analysis.
- Linux system logging with rsyslog.
- Firewall log investigation.
- Network connectivity testing.

### 9. Evidence and Project Files

- Screenshots and practical test evidence: "Screenshots" (./Screenshots/)
- Network topology diagram: "Network_Topology.mmd" (./Network_Topology.mmd)

Project Status

Practical implementation, testing, and documentation completed. Evidence is available in the repository. Final portfolio review remains.
