# Network Intrusion Detection System using Suricata

## Objective

The objective of this project is to set up a Network Intrusion Detection System (NIDS) using Suricata to detect suspicious network activities and generate alerts.

## Tool Used

* Suricata
* Kali Linux
* VirtualBox

## Features

* Network-based intrusion detection
* Custom ICMP detection rule
* Real-time network traffic monitoring
* Alert generation for suspicious activity
* Basic response mechanism

## Custom Rule

```text
alert icmp any any -> any any (msg:"ICMP Ping Detected"; sid:1000001; rev:1;)
```

## Steps Performed

1. Installed Suricata on Kali Linux.
2. Configured a custom ICMP detection rule.
3. Started the Suricata engine.
4. Generated network traffic using the `ping` command.
5. Verified intrusion detection through the `fast.log` alert file.
6. Created a simple response mechanism script (`response.sh`).

## Response Mechanism

The response script displays an intrusion alert message indicating that suspicious activity has been detected successfully.

## Result

The Suricata Network Intrusion Detection System successfully detected ICMP ping traffic and generated alerts in real time. The response mechanism executed successfully, demonstrating basic intrusion detection and alert handling.

## Screenshots

The project includes screenshots for:

* Suricata installation
* Custom rule configuration
* Suricata engine running
* Ping traffic generation
* Alert detection
* Response mechanism execution

## Conclusion

This project demonstrates the implementation of a basic Network Intrusion Detection System using Suricata. It successfully detects suspicious network activity and provides a simple response mechanism for intrusion alerts.
