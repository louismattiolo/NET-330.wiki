








# Tech Journal Entry – Lab 6-1: Configuring Static NAT


### Objective

The goal of this lab was to configure a static NAT translation so that a web server with a private IP (10.0.0.2) becomes reachable via a public IP (50.0.0.1). This allows devices on a separate network (30.0.0.0/8) to access the web server using its NAT-mapped public address.

***
## Lab Overview

In this lab, two routers (R0 and R1) and a web server were used. The web server, connected to Router 1, initially only had a private IP address. The assignment was to “masquerade” or map this private IP to a public IP using static NAT. Connectivity was verified by pinging key addresses and accessing the web server through a browser.
![image](https://github.com/user-attachments/assets/ede3eac1-4eac-4559-a1a8-a3496ab0fb6d)


# Configuration Steps

On Router 1 (R1)
```
R1> enable
R1# configure terminal
R1(config)# hostname R1
R1(config)# interface fastEthernet 0/0
R1(config-if)# ip address 10.0.0.1 255.0.0.0
R1(config-if)# no shutdown
R1(config-if)# exit
R1(config)# interface serial 0/0/0
R1(config-if)# ip address 20.0.0.2 255.0.0.0
R1(config-if)# no shutdown
R1(config-if)# exit
```

On Router 0 (R0)
```
R0> enable
R0# configure terminal
R0(config)# hostname R0
R0(config)# interface fastEthernet 0/0
R0(config-if)# ip address 30.0.0.1 255.0.0.0
R0(config-if)# no shutdown
R0(config-if)# exit
R0(config)# interface serial 0/0/0
R0(config-if)# ip address 20.0.0.1 255.0.0.0
R0(config-if)# clock rate 64000
R0(config-if)# bandwidth 64
R0(config-if)# no shutdown
R0(config-if)# exit
```

# Configuring Routing

**On Router 1 (R1)**

```R1(config)# ip route 30.0.0.0 255.0.0.0 20.0.0.1```


**On Router 0 (R0)**

```R0(config)# ip route 50.0.0.0 255.0.0.0 20.0.0.2```


Now you should be able to ping the router interfaces (20.0.0.1 and 30.0.0.1) from the connected PCs.


***


## Configuring Static NAT on Router 1

Defining NAT Interfaces
```
R1(config)# interface fastEthernet 0/0
R1(config-if)# ip nat inside
R1(config-if)# exit
R1(config)# interface serial 0/0/0
R1(config-if)# ip nat outside
R1(config-if)# exit
```

Creating the Static NAT Mapping
```R1(config)# ip nat inside source static 10.0.0.2 50.0.0.1```

This command maps the private IP address (10.0.0.2) of the web server to the public IP address (50.0.0.1).

## Testing and Verification

**Ping Test:**
After configuring NAT, PCs on the 30.0.0.0 network were able to ping the web server using its NAT-mapped address (50.0.0.1).

**Web Access:**
A web browser on one of the PCs was used to access the web server at http://50.0.0.1, confirming that the static NAT configuration was successful.

![image](https://github.com/user-attachments/assets/5c798d4a-441c-40f3-9be2-44f0b09a0bcf)
