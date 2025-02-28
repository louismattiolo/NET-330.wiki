# DHCP Server in Packet Tracer Lab




***


## Lab Prep

* Device: Generic Server (End Devices)
* Management VLAN IP: `10.9.10.2/24`
* Default Gateway: `10.9.10.1`


**Configure East-Core-Switch Fast Ethernet port 0/3**
```
east-csw-01>enable
east-csw-01#configure terminal
east-csw-01 (config)#interface FastEthernet0/3
east-csw-01 (config-if)#switchport access vlan 1
```

**Assigning IP Addresses to VLANs
```
east-csw-01> enable
east-csw-01# configure terminal
east-csw-01(config)# ip routing
east-csw-01(config)# interface vlan 1
east-csw-01(config-if)# ip address 10.9.10.1 255.255.255.0
east-csw-01(config-if)# no shutdown
east-csw-01(config-if)# exit
```


Add `no shutdown` after entering the IP address and mask.
Why? By default the VLAN 1 interface is disabled (shutdown). 

You should now be able to ping from your server to the router.


***

## Configuring DHCP Server & ServerPool

### Configure the DHCP Server

*  Add a Server device to the network.
*  Click on the server and navigate to the `Services` tab.
*  Select DHCP from the left menu.
*  Turn on the DHCP service.

### Create a DHCP Pool

 * In the DHCP settings, click on Add to create a new pool.
  * Enter the Pool Name (Management).
   * Set the Default Gateway (10.25.10.1).
   * Set the DNS Server (optional,8.8.8.8).
   * Set the Start IP Address and Subnet Mask ( 10.25.10.10 / 255.255.255.0).
   * Click Save to apply the changes to an existing pool, or use Add to make a new one.
   * Repeat for every VLAN/Subnet.

### Configure DHCP Relay
East-Core-Switch is the router for the VLANs. To get DHCP broadcasts from the VLANs the router has to orward them to the DHCP server.

* On East-Core-Switch:
```
configure terminal
interface vlan 100
ip address 10.25.11.1 255.255.255.0
ip helper-address 10.25.10.1
no shutdown
exit
```

Save the config

### Configure Devices

*  Go into the configuration on the Admin, Student, and Lab, PCs and change the Gateway from static to DHCP
*  Click on the PC, go to the Desktop tab, and open IP Configuration.
*  Select DHCP and check if the PC obtains an IP address automatically.




