## Starting Diagram <br>
<img src="https://github.com/user-attachments/assets/a29b78a1-700d-4549-8251-def371e7cfae" alt="Build-a-Net-Challenge" width="800"/>


***
## Part 1 Configuration

1. **BTV Router**
```
enable
configure t
hostname btv-router
interface FastEthernet 0/0
ip address 172.16.10.1 255.255.255.0
no shutdown
interface Serial 0/1/0
ip address 172.16.0.1 255.255.255.252
no shutdown

router ospf 1
default-information originate
network 172.16.10.0 0.0.0.255 area 0
network 172.16.0.0 0.0.0.3 area 0
```

2. **MTL Router**

```
enable
configure t
hostname mtl-router
interface FastEthernet 0/0
ip address 172.16.20.1 255.255.255.0
no shutdown
interface Serial 0/1/0
ip address 172.16.0.2 255.255.255.252
no shutdown

exit
router ospf 1
network 172.16.20.0 0.0.0.255 area 0
network 172.16.0.0 0.0.0.3 area 0
```


3. **BTV Multilayer Switch:**
```
enable
configure t
hostname btv-multilayer-switch
ip routing
interface vlan 1
no shutdown
interface vlan 5
no shutdown
ip address 172.16.5.1 255.255.255.0
interface vlan 6
no shutdown
ip address 172.16.6.1 255.255.255.0
interface vlan 10
no shutdown
ip address 172.16.10.2 255.255.255.0

interface range FastEthernet 0/2
switchport acess vlan 5
interface range FastEthernet 0.6
switchport access vlan 6
interface range FastEthernet 0/1
switchport access vlan 10

router ospf 10
network 172.16.5.0 0.0.0.255 area 0
network 172.16.6.0 0.0.0.255 area 0
network 172.16.10.0 0.0.0.255 area 0
```



***
## Configuring BGP
Now we can move on to the 2nd part of this lab. The goal is to use BGP to extend network connectivity to a Partner Network and a Customer Network. So let's break down what BGP is. 


### BGP (Border Gateway Protocol)

BGP is the core routing protocol used across the global internet, it exchanges reachability information between different networks, known as Autonomous Systems (AS). BGP makes routing decisions based on paths, policies, and rules configured by network administrators. It doesn't just find a path, but helps select the best path based on policy, not necessarily the shortest or fastest. Finally a good thing to know is there are two main types: eBGP (External BGP, between different ASes) and iBGP (Internal BGP, within the same AS).   


1. **Vermont ISP:**

```
enable
config t
hostname vermont-isp
interface FastEthernet 0/1
ip address 192.168.2.1 255.255.255.252
no shutdown
interface FastEthernet 0/0
ip address 192.168.1.1 255.255.255.252
no shutdown
router bgp 1010
neighbor 192.168.2.2 remote-as 3033
neighbor 192.168.1.2 remote-as 2054
network 192.168.1.0 mask 255.255.255.252
```
Here we are initializing the BGP Process & defining Local AS. ``bgp router-id <IP_address>`` <br>

Then we establish neighbor peering. So to define the remote BGP peers we simply do neighbor ``<ip> remote-as <remote_ASN> ``
<br>

Finally we do Network Advertisement. This specifies which IP prefixes originating from or transiting through our AS should be advertised via BGP. ```network <prefix> mask <mask>```
<br>
> Further security could be taken here using MD5 password authentication between peers. This would ensure peering only occurs between authorized routers. Requires identical passwords configured on both sides. The command for that is ```neighbor <ip> password <secret>```


2. **BTV Router:**

```
enable
configure t
interface FastEthernet0/1
ip address 192.168.2.2 255.255.255.0 
ip route 0.0.0.0 0.0.0.0 192.168.2.1
router bgp 3033
neighbor 192.168.2.1 remote-as 1010
redistribute ospf 1
network 192.168.2.0 mask 255.255.255.252
```
Take all the routes that OSPF process 1 knows about, and start telling your BGP neighbors about them as if they were BGP routes.
<br>

3. **Pacific ISP:**

```
enable
config t
hostname pacific-router
interface FastEthernet 0/0
ip address 192.168.1.2 255.255.255.252
no shutdown
interface FastEthernet 0/1
ip address 192.168.3.1 255.255.255.252
no shutdown
interface Serial 0/1/0
ip address 192.168.4.1 255.255.255.252
no shutdown
router bgp 2054
neighbor 192.168.1.1 remote-as 1010
neighbor 192.168.3.2 remote-as 34908
neighbor 192.168.4.2 remote-as 5132
network 192.168.3.0 mask 255.255.255.252
network 192.168.4.0 mask 255.255.255.252
```

4. **Customer Router:**

```
enable
config t
hostname customer-router
interface FastEthernet 0/0
ip address 10.200.24.1 255.255.255.0
no shutdown
interface Serial 0/1/0
ip address 192.168.4.2 255.255.255.252
no shutdown
router bgp 5132
neighbor 192.168.4.1 remote-as 2054
network 10.200.24.0 mask 255.255.255.0
```


5. **Partner-Router:**

```
enable
config t
hostname partner-router
interface FastEthernet 0/0
ip address 192.168.3.2 255.255.255.252
no shutdown
interface FastEthernet 0/1
ip address 10.15.6.1 255.255.255.0
no shutdown
router bgp 34908
neighbor 192.168.3.1 remote-as 2054
network 10.15.6.0 mask 255.255.255.0
```
