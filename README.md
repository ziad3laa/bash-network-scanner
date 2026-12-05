# bash-network-scanner

A small TCP port scanner written in pure Bash. No nmap or other scanning tools. I built it to learn how port scanning works.

## What it does

- Asks for a target IP and checks it with one ping (the scan stops if the target does not answer)
- Asks for a port range (1-65535) and scans each port in order
- Tests each port with a TCP connect through Bash's built-in /dev/tcp, with a 1 second timeout per port
- Prints each port as OPEN or CLOSE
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

Output from a real run against 127.0.0.1 with a web server listening on port 8000:

```
Welcome to mini scanner 
enter target ip : 127.0.0.1
please wait...................
Port Range from 1-65535 : 7998-8001
================ Network scanner ================
1. Target ip : 127.0.0.1 
2. status : ping target reachable
3. port range :7998-8001 
portnum     state     service 
7998          CLOSE     Unknown
7999          CLOSE     Unknown
8000          OPEN      Unknown 
8001          CLOSE     Unknown
==================================================
 End 
==================================================
time spent : 0m 1s 
```

## Limitations

- Ports are scanned one at a time, so big ranges are slow
- TCP only, no UDP
- Needs the target to answer ping
- Service names come from a fixed list, not from banner grabbing

## Disclaimer

Only scan devices you own or have written permission to scan. This is for learning.
