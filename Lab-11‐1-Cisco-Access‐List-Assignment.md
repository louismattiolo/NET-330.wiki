## Introduction to Lab 11-1

For this lab we are given a starting file that includes a Packet Tracer Activity. This interactive Packet Tracer Activity includes steps and interactive prompts to help guide you to completion. We will be skipping Step 4 (VTY lines). 

**NOTE**: There is a Typo in this Activity File. PC5's IP starts with `192.168` **not** 192.169 like the guide says


***
## Configuring a Standard ACL
We need to block the 192.168.11.0/24 network inbound on Router 3 using a standard ACL.

Router 3: 
```
enable
configure t

ip access-list standard STND-1
deny 192.168.11.0 0.0.0.255
permit any
exit
interface serial 0/0/0
ip access-group STND-1 in

exit
exit
copy run start
```
* PC3 Should not be able to ping PC5
* PC1 should be able to ping PC5
* Router 3 now should block traffic inbound from the 192.168.11.0/24 address 

***


## Configuring an Extended ACL
Now we need to block the network 192.168.10.0/24 from going to the internet.

Router 2:
```
enable
configure t

ip access-list extended EXTEND-1
deny ip 192.168.10.0 0.0.0.255 host 200.200.200.1
permit ip any any
exit
interface serial 0/0/0
ip access-group EXTEND-1 out

exit
exit
copy run start
```

