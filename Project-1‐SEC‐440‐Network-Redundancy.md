# Requirements 
Configure and Network the following systems; vyos01, vyos02, xubuntu-wan, xubuntu-lan, web01
Redundant WAN and LAN

The WAN interface on vyos1 and vyos2 should be redundant so that addressing a single IP address will route to whichever vyos router is currently active.
Your redundant WAN interface should be configured to port forward
http to web01 on the LAN.

ssh to web01 on the LAN, this should also be augmented with MFA and root SSH disabled.

Your LAN based systems should also have a redundant default gateway of 10.0.5.1 where either of the two routers providing gateway services can be taken offline without an interruption in service.

No vyos firewall zones or rules are required for Project 1.

# Configuration

## vyos01

## vyos02

## xubuntu-lan

## xubuntu-wan

## web01
