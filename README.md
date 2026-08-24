Week 8 – Enterprise Network Infrastructure, Security & Disaster Recovery Capstone

Project Overview

This project was completed as a Week 8 Enterprise Network Infrastructure, Security & Disaster Recovery Capstone using GNS3.

The objective was to design, configure, secure, test, and troubleshoot a large-scale enterprise network integrating multiple networking technologies into one environment.

Enterprise Architecture

The network design includes:

Headquarters network

Core and distribution routing

Access-layer switching

Branch connectivity

Data Center services

DMZ

Simulated Internet/ISP connectivity

Network Operations Center (NOC)

Primary and backup WAN paths

Key Technologies

Routing

OSPF Multi-Area

OSPF Authentication

Passive Interfaces

Route Summarization

Default Route Propagation

Floating Static Routes

Route Redistribution

Route Filtering

Prefix Lists

Route Maps

WAN and Redundancy

Primary WAN links

Secondary/backup WAN links

PPP

CHAP Authentication

WAN failover testing

VPN

GRE Tunnels

GRE over IPsec

Site-to-Site IPsec

IKE Phase 1

Pre-shared Authentication

IKE Policies

IPsec Phase 2

Transform Sets

Crypto ACLs

Crypto Maps

NAT Exemption

Firewall and DMZ

The network security design includes:

Zone-Based Firewall

INSIDE Zone

OUTSIDE Zone

DMZ Zone

Zone Pairs

Class Maps

Policy Maps

Controlled traffic inspection

Security policy:

Traffic Direction

Policy

INSIDE → OUTSIDE

Allowed

INSIDE → DMZ

Controlled

OUTSIDE → DMZ

Limited

OUTSIDE → INSIDE

Denied

DMZ → INSIDE

Denied or explicitly controlled

VLAN Design

VLAN

Department / Purpose

VLAN 10

Management

VLAN 20

HR

VLAN 30

Finance

VLAN 40

IT

VLAN 50

Sales

VLAN 60

Training

VLAN 70

Guest

VLAN 80

Servers

VLAN 90

Network Management

VLAN 100

DMZ

Important security requirements include:

Finance isolation

Guest network restrictions

Training network restrictions

Protected Management access

Layer 2 Security

The switching environment includes:

Port Security with Sticky MAC

DHCP Snooping

Dynamic ARP Inspection

IP Source Guard

BPDU Guard

Root Guard

Storm Control

Shutdown of unused ports

Secure Device Management

Management security includes:

SSH Version 2

AAA

Local user authentication

Administrative privilege control

Secure VTY access

Console security

Password encryption

Login blocking

Session timeout

MOTD banner

Telnet disabled

Enterprise Services

The project includes planning and testing for:

DHCP

DNS

HTTP/HTTPS

FTP/TFTP

NTP

Syslog

SNMP

A dedicated Network Management environment is used for monitoring important network devices and services.

Verification Commands

Router Verification

show ip interface brief
show interfaces
show ip route
show ip protocols
show ip ospf neighbor
show ip ospf interface
show ip nat translations
show ip nat statistics
show crypto isakmp sa
show crypto ipsec sa
show zone-pair security
show policy-map type inspect
show users
show ssh
show logging
show ntp associations

Switch Verification

show vlan brief
show interfaces trunk
show etherchannel summary
show spanning-tree
show port-security
show ip dhcp snooping

End-to-End Testing

The network should be tested using:

Ping

Traceroute

DNS resolution

HTTP/HTTPS connectivity

FTP/TFTP transfer

VPN connectivity testing

Primary WAN failure testing

Backup path verification

DMZ access testing

Troubleshooting

The troubleshooting process focuses on identifying issues across multiple layers.

Possible Layer 2 Issues

Incorrect VLAN assignment

Trunk mismatch

Native VLAN mismatch

EtherChannel mismatch

STP issues

Port Security violations

DHCP Snooping errors

Possible Routing Issues

Incorrect OSPF area

Incorrect network statement

Authentication mismatch

Router ID problems

Missing routes

Summarization errors

Redistribution problems

Route-map errors

Administrative distance problems

Possible WAN and VPN Issues

PPP mismatch

CHAP username/password mismatch

GRE tunnel problems

Incorrect IPsec configuration

Crypto ACL errors

NAT interference with VPN traffic

Possible Service Issues

DHCP gateway errors

DNS configuration errors

NTP synchronization problems

Syslog connectivity problems

SNMP configuration problems

Disaster Recovery

The network design supports troubleshooting and recovery from multiple failures, including:

Primary WAN failure

OSPF adjacency failure

VPN tunnel failure

Incorrect NAT of VPN traffic

DNS failure at a branch

Syslog interruption

Firewall policy blocking required traffic

The troubleshooting method is:

Identify symptoms.

Check interface status.

Check Layer 2 connectivity.

Verify routing and OSPF.

Check WAN connectivity and CHAP.

Verify GRE/IPsec and NAT.

Check firewall policies.

Verify enterprise services.

Apply the required fix.

Perform end-to-end testing again.

Conclusion

This Week 8 Enterprise Network Capstone combines enterprise routing, switching, VLAN segmentation, WAN redundancy, VPN, firewall security, DMZ design, Layer 2 security, secure device management, enterprise services, monitoring, verification, and troubleshooting in a single GNS3 environment.

The project demonstrates practical skills in designing and managing a secure, scalable, and resilient enterprise network.
