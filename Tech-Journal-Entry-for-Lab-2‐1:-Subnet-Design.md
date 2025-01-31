# Tech Journal Entry for Lab 2-1: Subnet Design

## Overview
This journal entry documents the key tasks and commands used during Lab 2-1, focusing on subnet design and basic configuration of Cisco switches and routers. The lab covered navigating different modes on a Cisco device, creating VLANs, setting access and trunk ports, and configuring interfaces in ranges.

---

## 1. Navigating Different Modes on a Cisco Switch/Router

Cisco devices operate in different modes, each with specific privileges and capabilities. Below are the commands to navigate between modes and how to identify the current mode:

### Commands:
- **User EXEC Mode**: This is the default mode when you log in. It has limited access to monitoring commands.
```
Switch> enable
Switch#
```
**Global Configuration Mode**: Allows configuration of the device.
```
Switch# configure terminal
Switch(config)#
```
**Interface Configuration Mode**: Used to configure specific interfaces.
```
Switch(config)# interface GigabitEthernet0/1
Switch(config-if)#
```

***

## Creating VLANs on a Switch

**Create a VLAN**:
```
Switch(config)# vlan 10
Switch(config-vlan)# name Sales
```
10 is the VLAN ID, and Sales is the name assigned to the VLAN.

**View VLANs**:
```
Switch# show vlan brief
```
**Delete a VLAN**:
```
Switch(config)# no vlan 10
```

***

##  Setting Access and Trunk Ports on a Switch

Ports on a switch can be configured as either access ports (for a single VLAN) or trunk ports (for multiple VLANs).

**Set an Access Port**:
```
Switch(config)# interface GigabitEthernet0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10
```
This configures the port as an access port for VLAN 10.

**Set a Trunk Port**:
```
Switch(config)# interface GigabitEthernet0/2
Switch(config-if)# switchport mode trunk
```
This configures the port as a trunk port to carry traffic for multiple VLANs.

**Verify Port Configuration**:
```
Switch# show interfaces trunk
Switch# show interfaces switchport
```

## Configuring Interfaces in Ranges
When configuring multiple interfaces with the same settings, you can use interface ranges to save time.

**Configure a range of interfaces**:
```
Switch(config)# interface range GigabitEthernet0/1 - 5
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 20
```
This applies the access mode and VLAN 20 to interfaces 1 through 5.

**Verify the configuration**:
```
Switch# show running-config interface GigabitEthernet0/1
Switch# show running-config interface GigabitEthernet0/2
```

