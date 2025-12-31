# Home Network Configuration & Troubleshooting Lab

## Overview
Designed a small NAT-based VM lab to test network configuration and troubleshooting techniques relevant to field service and network support roles.

## Topology
ISP -> Home Router -> Host OS -> Ubuntu VM (NAT)

## Tools
Ubuntu (VirtualBox), ip, iproute2, ping, tcpdump, Wireshark (optional)

## Steps performed
1. Verified interfaces and routes: `ip addr`, `ip route`
2. Tested connectivity: `ping 8.8.8.8`, `ping google.com`
3. Captured traffic: `sudo tcpdump -i enp0s3 -w capture.pcap`

## Troubleshooting Scenarios
### Scenario 1 — Interface Down/Up
- Commands:
  - `sudo ip link set enp0s3 down`
  - `sudo ip link set enp0s3 up`
- Observed: ping to 8.8.8.8 failed when down; restored when up.
- Resolution: re-enabled interface.

### Scenario 2 — DNS Failure
- Commands:
  - `sudo cp /etc/resolv.conf /etc/resolv.conf.bak`
  - `echo "nameserver 192.0.2.1" | sudo tee /etc/resolv.conf`
- Observed: ping by name failed; ping by IP succeeded.
- Resolution: restored `resolv.conf` backup.

### Scenario 3 — Incorrect Default Route
- Commands:
  - `sudo ip route add default via 192.0.2.254`
  - `sudo ip route del default via 192.0.2.254`
  - `sudo dhclient -v`
- Observed: adding wrong gateway broke connectivity; DHCP restored correct routing.

## Packet Capture
- File: `capture.pcap` (contains DNS and ICMP traffic)
- Notes: DNS queries and ICMP echo packets visible; used Wireshark filter `dns || icmp`.

## Lessons Learned
- Basic interface and routing errors can be diagnosed quickly with `ip`, `ping`, and `tcpdump`.  
- DNS failures can appear as "no internet" but pinging IP clarifies issue.  
- Always check routing table before deep troubleshooting.

## Files
- ip_addr.txt
- ip_route.txt
- resolv_conf.txt
- ping_ip.txt
- ping_dns.txt
- capture.pcap
