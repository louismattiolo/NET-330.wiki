### What is OSPF? <br>
Open Shortest Path First (OSPF) is a link-state  **routing protocol**  used in large-scale networks to dynamically determine the best path for data packets. Unlike distance-vector protocols like RIP, OSPF builds a topological map of the network, allowing routers to make smarter routing decisions.

OSPF **authentication** is a security measure that ensures OSPF routing updates come from trusted routers. It verifies the identity of neighboring OSPF routers, preventing unauthorized routers from injecting false routing information. This is primarily achieved through methods like plain-text or, more securely, MD5 authentication, where routers exchange and verify authentication keys. Newer standards also include HMAC-SHA authentication.

***
## Configuring OSPF

1. **Create the instance**

   ```(config)# router ospf {instance number}``` 



2. **Advertise networks**

   ```(config-router)# network {network ID} {reverse subnet} area [area num]```

Repeat this for all networks to advise them


***
## Securing OSPF 

1. On each interface with OSPF activated:

``` (config-interface)# ip ospf message-digest-key [key num] md5 [password] ```

2. In the OSPF instance configuration 

```(config-router)# area [area num] authentication message-digest```

