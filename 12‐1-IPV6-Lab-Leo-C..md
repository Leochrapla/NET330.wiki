# Intro to IPv6

goal of this lab is to ping between an IPv6 host at Champlain and an IPv6 host at Middlebury, going through the VTEL ISP router.

## Champlain Router

to Begin we are going to set up the inside interface on CC-R.

1. open the CLI on CC-R and enter config mode
2. `ipv6 general-prefix champ-pre 2620:E4:C000::/64`
3. `ipv6 unicast-routing`
4. `interface fastethernet0/1`
   - `ipv6 address 2620:E4:C000::1/64`
   - `no shutdown`

## Champlain Host

now we are going to give the host an address with SLAAC.

1. `Champlain Host > Desktop > IP Configuration > IPv6 Configuration > Auto Config`
2. the address should populate starting with `2620:E4:C000`
3. from the command prompt run `ping 2620:e4:c000::1`

## Middlebury

same steps as above, just with the Middlebury prefix.

1. on MC-R enter config mode
2. `ipv6 general-prefix midd-pre 2001:1890:139D::/64`
3. `ipv6 unicast-routing`
4. `interface fastethernet0/1`
   - `ipv6 address 2001:1890:139D::1/64`
   - `no shutdown`
5. `Middlebury Host > Desktop > IP Configuration > IPv6 Configuration > Auto Config`
6. from the command prompt run `ping 2001:1890:139d::1`

## VTEL Router

next we are going to bring up the ISP router.

1. on VTEL Router enter config mode
2. `ipv6 unicast-routing`
3. `interface fastethernet0/0`
   - `ipv6 address 1800:2200:185::/64 eui-64`
   - `no shutdown`
4. exit config mode and run `show ipv6 interface brief` to see the address

## ISP Interfaces

now we are going to have CC-R and MC-R pull an address from VTEL. do this on both routers.

1. `interface fastethernet0/0`
   - `ipv6 address autoconfig`
   - `no shutdown`
2. run `show ipv6 interface brief` and check for a `1800:2200:185` address
3. ping the VTEL addresses between the routers

## RIP

last we are going to turn on RIP so the routers share their networks.

1. on CC-R and MC-R, under both `fastethernet0/0` and `fastethernet0/1`:
   - `ipv6 rip process1 enable`
2. on VTEL Router, under `fastethernet0/0`:
   - `ipv6 rip process1 enable`
3. once this is done run `show ipv6 route` on all 3 routers, you should see all of the networks:

## Final Ping

run `ipconfig` on Middlebury Host to grab its address, then ping it from Champlain Host:


Done!!!

formatting and creation of this tech doc was made with the assistance of AI