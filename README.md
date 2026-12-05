# bash-network-scanner

A small TCP port scanner written in pure Bash. No nmap or other scanning tools. I built it to learn how port scanning works.

## What it does

- Asks for a target IP and checks it with one ping (the scan stops if the target does not answer)
- Asks for a port range (1-65535) and scans each port in order
- Tests each port with a TCP connect through Bash's built-in /dev/tcp, with a 1 second timeout per port
- Prints each port as OPEN or CLOSE
- For open ports, reads the service banner (the first line the service sends, or the Server header for HTTP) and shows it in a version column
- Shows the service name for 35 common ports (SSH, HTTP, SMB, RDP, MySQL, ...), or Unknown
- Prints how long the scan took
- Saves the result to `Report/<ip>.txt`

## Requirements

- Linux with Bash 4 or newer (it uses an associative array)
- `ping` and `timeout` (coreutils)
- macOS ships Bash 3.2, so it will not run there without a newer Bash

## Usage

```bash
chmod +x scanner.sh
./scanner.sh
```

Enter the target IP, then the port range, for example `20-80`.

## Example

Output from a real run against local test listeners on 127.0.0.1 (small servers I started that send FTP, SSH and SMTP style banners, plus an HTTP server that sends a Server header on port 8090). This is not a run against a real service. The ping check was bypassed in this run because ping was blocked in the sandbox.

```
portnum     state     service   version
8020          CLOSE     Unknown
8021          OPEN      Unknown   220 (vsftpd 2.3.4)
8022          OPEN      Unknown   SSH-2.0-OpenSSH_4.7p1 Debian-8ubuntu1
8023          CLOSE     Unknown
8024          CLOSE     Unknown
8025          OPEN      Unknown   220 test-host.localdomain ESMTP Postfix (Ubuntu)
```

## Limitations

- Ports are scanned one at a time, so big ranges are slow
- TCP only, no UDP
- Needs the target to answer ping
- Service names come from a fixed list
- The version column is the raw banner, only for plain-text services. HTTP is probed on ports 80, 8080 and 8443 only, and TLS ports show unknown
- Each open port can add up to 2 extra seconds for banner grabbing

## Disclaimer

Only scan devices you own or have written permission to scan. This is for learning.
