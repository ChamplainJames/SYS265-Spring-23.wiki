

Here are the steps to allow port 161/UDP for SNMP service through a firewall using Putty:
Connect to your server using Putty.
Identify the firewall software you are using (e.g. iptables, firewalld, etc.).
Based on the firewall software, use the appropriate commands to open port 161/UDP.
sudo firewall-cmd --add-port=161/udp --permanent
sudo firewall-cmd --reload