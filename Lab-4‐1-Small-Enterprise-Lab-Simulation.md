# Lab 4-1: Small Enterprise Class Lab

in this lab we are going to build out a three site hospital network in packet tracer. each site gets a multilayer switch handling inter vlan routing, two edge switches for the wings, and a clinic and admin pc.

## VLAN Assignments

| VLAN Name | VLAN # | Net/Mask | Default Gateway |
| --- | --- | --- | --- |
| West Clinic | 100 | 192.168.10.0/24 | 192.168.10.1 |
| West Admin | 110 | 192.168.11.0/24 | 192.168.11.1 |
| Central Clinic | 200 | 192.168.20.0/24 | 192.168.20.1 |
| Central Admin | 210 | 192.168.21.0/24 | 192.168.21.1 |
| East Clinic | 300 | 192.168.30.0/24 | 192.168.30.1 |
| East Admin | 310 | 192.168.31.0/24 | 192.168.31.1 |
| Backbone | 50 | 192.168.50.0/24 | |

## Topology

to Begin we need to get the devices placed and cabled.

1. drag out 3 `3560-24PS` multilayer switches, one per site
2. drag out 6 `2960-24TT` switches, a north and south wing switch per site
3. drag out 6 PCs, a clinic and an admin pc per site
4. cable each MLS to its wing switches with crossover, `Fa0/1` to the north wing and `Fa0/2` to the south wing, both landing on `Fa0/24`
5. cable the clinic pc to `Fa0/1` on the north wing switch and the admin pc to `Fa0/11` on the south wing switch with straight through

leave the gig ports open, those are for the backbone later on.

## MLS Config

now we are going to configure the multilayer switch at each site. west is shown below, central and east are the same steps with their own vlan numbers and subnets.

```
hostname West-MLS
ip routing
vlan 100
 name West-Clinic
vlan 110
 name West-Admin
vlan 50
 name Backbone
interface vlan 100
 ip address 192.168.10.1 255.255.255.0
 no shutdown
interface vlan 110
 ip address 192.168.11.1 255.255.255.0
 no shutdown
interface range fastEthernet 0/1-2
 switchport trunk encapsulation dot1q
 switchport mode trunk
```

the encapsulation line has to go in before `switchport mode trunk` or the 3560 will reject it.

check it with `show interfaces trunk` and `show ip route`, both svis should be up and you should have two connected routes.

## Edge Switch Config

next we are going to set up the wing switches. each one carries both vlans so a pc can plug into either wing and still land in the right subnet.

```
hostname North-West-Wing-SW
vlan 100
 name West-Clinic
vlan 110
 name West-Admin
interface range fastEthernet 0/1-10
 switchport mode access
 switchport access vlan 100
interface range fastEthernet 0/11-20
 switchport mode access
 switchport access vlan 110
interface fastEthernet 0/24
 switchport mode trunk
```

go through the usual steps of doing this on all six edge switches, only the hostname and the vlan numbers change.

there is no `switchport trunk encapsulation` command on the 2960, skip that line here.

verify with `show vlan brief`, `Fa0/24` drops off the list once it becomes a trunk.

## PC Addressing

now we are going to address the pcs. click the pc and go to `Desktop > IP Configuration > Static`, then enter the following information:

- West-Clinic PC `192.168.10.10` and West-Admin PC `192.168.11.10`
- Central-Clinic PC `192.168.20.10` and Central-Admin PC `192.168.21.10`
- East-Clinic PC `192.168.30.10` and East-Admin PC `192.168.31.10`

all of them use `255.255.255.0` and the `.1` of their own subnet as the gateway.

![PC IP configuration](screenshots/ip-config.png)

test inside one site first, the clinic pc should ping the admin pc at the same site.

## Backbone

now we are going to tie the three sites together over vlan 50.

1. crossover from West-MLS `Gi0/1` to Central-MLS `Gi0/1`
2. crossover from Central-MLS `Gi0/2` to East-MLS `Gi0/1`

then trunk the gig ports and put an svi on vlan 50 at each site.

```
interface gigabitEthernet 0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
interface vlan 50
 ip address 192.168.50.1 255.255.255.0
 no shutdown
```

- central uses `interface range gigabitEthernet 0/1-2` and `192.168.50.2`
- east uses `Gi0/1` and `192.168.50.3`

from West-MLS, ping `192.168.50.2` and `192.168.50.3` before moving on.

## Routing

now we are going to write static routes so each MLS knows where the other four subnets live.

```
ip route 192.168.20.0 255.255.255.0 192.168.50.2
ip route 192.168.21.0 255.255.255.0 192.168.50.2
ip route 192.168.30.0 255.255.255.0 192.168.50.3
ip route 192.168.31.0 255.255.255.0 192.168.50.3
```

same steps as above on central and east, each one pointing at the other two backbone addresses.

`show ip route` should be up to seven entries now, three connected and four static.

## Testing

from the West-Clinic PC open the command prompt and run `ping 192.168.31.10`. run it twice, the first attempt drops a packet to arp.

![West Clinic to East Admin ping](screenshots/final-ping.png)

## Saving

once this is done run `copy run start` on all nine devices, otherwise none of it survives a reboot.

Done!!!
* formatting and creation of this tech doc was made with the assistance of AI
