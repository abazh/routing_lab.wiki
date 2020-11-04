Welcome to the routing_lab wiki!
# Configuring Routers
Before configuring the routers, you need to refer to the [topology](https://github.com/abazh/routing_lab/blob/master/Topology_Adjar2020.jpg). The scenario we suggest is to run OSPF on AS100, RIP on AS200, and iBGP on AS300, while eBGP for the inter-as networks. All routers are using a docker image based on [FRR](https://hub.docker.com/r/frrouting/frr). You also need to follow all preliminary commands as described in [README](https://github.com/abazh/routing_lab/blob/master/README.md)

## Configuring OSPF and eBGP on AS100 
There are 3 routers in this AS100: R1, R2, and BR01. There are also several network prefixes:
  * client1 = 10.10.1.0/24 as OSPF area 1 and client2 = 10.10.2.0/24 as OSPF area 2
  * router12 = 10.10.0.0/29, router1 = 10.10.0.8/29, and router2 = 10.10.0.16/29 as OSPF area 0

1. Use your terminal console to access FRR configuration console on each router:
   * `$ docker exec -it R1 vtysh`
   > if you are new to vtysh, please read FRR [User Guide](http://docs.frrouting.org/en/latest/)
   > to continue with steps 2 to 5 below, you must first enter each router by running the above command and change R1 or R2 or BR01 as needed
2. OSPF on router R1:
   * `R1# configure terminal`
   > you can also an alias command such as **conf t**
   * `R1(config)# router ospf`
   > this is a start to configure OSPF 
   * `R1(config-router)# network 10.10.1.0/24 area 1`
   > defining network prefix for area 1
   * `R1(config-router)# network 10.10.0.0/29 area 0`
   > defining network prefix for area 0 (backbone area)
   * `R1(config-router)# network 10.10.0.8/29 area 0`
   * `R1(config-router)# exit`
   * `R1(config)# exit`
   * `R1# write`
   > when you finished configuring all network prefixes attach to R1, you can end the configuration session and save ("write" command) the FRR configuration after typing "exit" several times, or if you just want to leave the session - press "Ctrl+d" button
3. OSPF on router R2:
   > Similar to R1, you need to configure all network prefixes attach to R2 in OSPF
   * `R2# conf t`
   * `R2(config)# router ospf`
   * `R2(config-router)# network 10.10.2.0/24 area 2`
   > defining network prefix for area 2
   * `R2(config-router)# network 10.10.0.0/29 area 0`
   > defining network prefix for area 0 (backbone area)
   * `R2(config-router)# network 10.10.0.16/29 area 0`
   * `R2(config-router)# exit`
   * `R2(config)# exit`
   * `R2# write`
   > Press "Ctrl+d" button to end session on R2
4. OSPF on router BR01:
   > BR01 is the border router for AS100, you will also need to configure BGP in this router later
   * `BR01# conf t`
   * `BR01(config)# router ospf`
   * `BR01(config-router)# network 10.10.0.8/29 area 0`
   * `BR01(config-router)# network 10.10.0.16/29 area 0`
   > BR01 will only serve OSPF area 0
   * `BR01(config-router)# default-information originate always`
   > this is to send default route (0.0.0.0/0) from BR01 to all OSPF routers in AS100
   * `BR01(config-router)# exit`
   * `BR01(config)# exit`
   * `BR01# write`
   > Press "Ctrl+d" button to end session on BR01
5. BGP on router BR01:
   * `BR01# conf t`
   * `BR01(config)# router bgp 100`
   > configure BGP in AS100
   * `BR01(config-router)# no bgp ebgp-requires-policy`
   > This is to disable the default filtering BGP policy, you still be able to do inbound or outbound policy
   * `BR01(config-router)# neighbor 10.10.100.253 remote-as 300`
   > eBGP peering with AS300 on peer router 10.10.100.253
   * `BR01(config-router)# neighbor 10.10.120.254 remote-as 200`
   > eBGP peering with AS200 on peer router 10.10.120.254
   * `BR01(config-router)# address-family ipv4`
   > Defining network prefixes to advertise to other ASes (100 and 200)
   * `BR01(config-router-af)# network 10.10.0.0/24`
   * `BR01(config-router-af)# network 10.10.1.0/24`
   * `BR01(config-router-af)# network 10.10.2.0/24`
   * `BR01(config-router-af)# exit`
   * `BR01(config-router)# exit`
   * `BR01(config)# exit`
   * `BR01# write`
   > Press "Ctrl+d" button to end session on BR01
6. Routes testing between clients C1 and C2:
   * `docker exec -it C1 traceroute -n C2`
   > Remember, docker network using bridge mode network always set the default gateway on each connected container, don't forget to reset the default gateway on each client and each router. You can refer to example command in [route_clean.sh](https://github.com/abazh/routing_lab/blob/master/route_clean.sh) or [route_clean.ps1](https://github.com/abazh/routing_lab/blob/master/route_clean.ps1).
   > Upon successful configuration, your traceroute may result like below
   * `traceroute to C2 (10.10.2.2), 30 hops max, 46 byte packets`
   * `1  10.10.1.254  0.030 ms  0.027 ms  0.029 ms`
   * `2  10.10.0.6  0.027 ms  0.029 ms  0.027 ms`
   * `3  10.10.2.2  0.028 ms  0.029 ms  0.031 ms`
   

## Configuring RIP and eBGP on AS200
...

## Configuring iBGP and eBGP on AS300 
... 