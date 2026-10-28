
in this lab we are going to configure ospf across 4 routers so the east pc can ping the west pc. X = 22 for all addressing.

## File Setup

to Begin open the starter file and save it with your name.

1. open `NET-330-Lab-OSPF-Starter-1.pkt`
2. `File > Save As` and name it `Leo-Chrapla-NET-330-Lab-OSPF.pkt`
3. turn on port labels: `Options > Preferences > Interface > Always Show Port Labels in Logical Workspace`

## Hostnames

now we are going to set the hostname on each router and turn on all the ports.

1. click the router, go to the CLI tab, type `no` if it asks about the initial config dialog
2. run the following on each router, swapping in the right hostname:
   - `enable`
   - `configure terminal`
   - `hostname Leo-Border-Router1`
   - `interface range g0/0 - 2`
   - `no shutdown`
   - `end`
3. same steps as above for `Leo-East-Router2`, `Leo-DataCenter-Router3`, and `Leo-West-Router4`

## Port Mapping

next we are going to find out which port goes to which router.

1. on DataCenter, East, and West run `show cdp neighbors`
2. the Local Intrfce column is your port, Port ID is the neighbor's port

you should end up with this:

- Border g0/0 to DataCenter g0/2
- East g0/0 to DataCenter g0/0
- West g0/0 to DataCenter g0/1
- East g0/1 to East-Switch
- West g0/1 to West-Switch

## Interface IPs

now we are going to put ips on the router interfaces. router acting as gateway gets the first usable address, the other side gets the next one.

1. Border-Router1:
   - `configure terminal`
   - `interface g0/0`
   - `ip address 10.22.1.1 255.255.255.248`
   - `end`
   - `write memory`
2. DataCenter-Router3:
   - `interface g0/2` > `ip address 10.22.1.2 255.255.255.248`
   - `interface g0/0` > `ip address 10.22.1.22 255.255.255.252`
   - `interface g0/1` > `ip address 10.22.1.33 255.255.255.252`
3. East-Router2:
   - `interface g0/0` > `ip address 10.22.1.21 255.255.255.252`
   - `interface g0/1` > `ip address 10.22.20.1 255.255.255.0`
4. West-Router4:
   - `interface g0/0` > `ip address 10.22.1.34 255.255.255.252`
   - `interface g0/1` > `ip address 10.22.40.1 255.255.255.0`
5. `write memory` on each router once this is done
6. check with `show ip interface brief`, every configured port should be up up

## PC Addressing

next we are going to set static ips on the pcs. `Desktop > IP Configuration > Static`

1. East-PC enter the following information:
   - IP: `10.22.20.10`
   - Mask: `255.255.255.0`
   - Gateway: `10.22.20.1`
2. West-PC enter the following information:
   - IP: `10.22.40.10`
   - Mask: `255.255.255.0`
   - Gateway: `10.22.40.1`
3. ping the gateway from each pc to make sure they work

## OSPF

now we are going to configure ospf on each router and advertise all of its directly connected networks in area 0. wildcard mask is just 255 minus the subnet mask (/29 = `0.0.0.7`, /30 = `0.0.0.3`, /24 = `0.0.0.255`).

1. Border-Router1:
   - `configure terminal`
   - `router ospf 1`
   - `network 10.22.1.0 0.0.0.7 area 0`
   - `end`
   - `write memory`
2. DataCenter-Router3:
   - `router ospf 1`
   - `network 10.22.1.0 0.0.0.7 area 0`
   - `network 10.22.1.20 0.0.0.3 area 0`
   - `network 10.22.1.32 0.0.0.3 area 0`
3. East-Router2:
   - `router ospf 1`
   - `network 10.22.1.20 0.0.0.3 area 0`
   - `network 10.22.20.0 0.0.0.255 area 0`
4. West-Router4:
   - `router ospf 1`
   - `network 10.22.1.32 0.0.0.3 area 0`
   - `network 10.22.40.0 0.0.0.255 area 0`
5. `write memory` on each router once this is done
6. wait about 30 seconds then run `show ip ospf neighbor`, every neighbor should say FULL

## Testing

last we are going to make sure everything can talk.

1. on East-PC `Desktop > Command Prompt` and run `ping 10.22.40.10`
2. run `show ip route` on DataCenter, East network and West network should show up as `O`
3. run `show ip route` on East
4. run `show ip route` on West

Done!!!    
*formatting and creation of this tech doc was made with the assistance of AI