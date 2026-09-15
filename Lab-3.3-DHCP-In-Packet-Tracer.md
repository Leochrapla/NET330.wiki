# DHCP in Packet Tracer

for this lab we set up dhcp on the server we added in the lab prep so the clients pull addresses instead of getting them typed in by hand. this builds on the 10.9.0.0/16 design from lab 2-1.

## Server Setup

start by renaming the server. click it > Config > Display Name and set it to `DHCP-01`.

then go to Services > DHCP and set Service to On.

## serverPool

serverPool is the default pool and it cannot be removed, so we are using it for vlan 1 management. it is already selected when you open the panel.

set the start address to `10.9.0.100`, leave the gateway at `10.9.0.1` and the mask at `255.255.255.0`, set max users to 150, then hit Save.

## Pools

now we are going to build a pool for each user vlan. type the pool name, fill in the fields, leave dns and tftp at `0.0.0.0`, then hit Add.

- **FacStaff**, vlan 100: gateway `10.9.1.1`, start `10.9.1.100`, mask `255.255.255.0`, 150 users
- **Student**, vlan 110: gateway `10.9.2.1`, start `10.9.2.100`, mask `255.255.254.0`, 411 users
- **Lab1**, vlan 130: gateway `10.9.4.1`, start `10.9.4.20`, mask `255.255.255.192`, 35 users
- **Lab2**, vlan 140: gateway `10.9.4.129`, start `10.9.4.150`, mask `255.255.255.128`, 65 users

Add creates a new pool, Save overwrites the one that is currently highlighted. they are two different buttons and it matters.

the start addresses sit above the existing statics so nothing collides. max users is counted so the pool stops before the broadcast address, which is why student is 411 and not 412.

all five should be listed at the bottom of the panel when you are done.

## Test Client

next we are going to drop a pc straight on the core to prove the server works before dealing with relay.

on East-Core-Switch-01:

1. `configure terminal`
2. `interface fastEthernet 0/4`
3. `switchport mode access`
4. `switchport access vlan 1`
5. `end`

connect the pc F0 to Fa0/4 with a copper straight through, then go to the pc > Desktop > IP Configuration and select DHCP. it should come back with `10.9.0.100`.

## Helper Addresses

dhcp requests are broadcasts so they stop at the router. the helper address tells each vlan interface to forward them to the server.

on East-Core-Switch-01:

1. `configure terminal`
2. `interface vlan 100`
3. `ip helper-address 10.9.0.2`
4. `interface vlan 110`
5. `ip helper-address 10.9.0.2`
6. `interface vlan 130`
7. `ip helper-address 10.9.0.2`
8. `interface vlan 140`
9. `ip helper-address 10.9.0.2`
10. `end`

it is the same address on all four because it points at the server, not at the vlan. vlan 1 does not need one since it already reaches the server directly.

check it with `show ip interface vlan 100` and look for the helper address line.

## Client Switchover

go to each pc and laptop > Desktop > IP Configuration and select DHCP.

- East-Edge-01: FacStaff-01, FacStaff-02, Student-01, Student-02
- East-Edge-02: FacStaff-03, FacStaff-04, Student-03, Student-04, Lab1-01, Lab1-02
- West-Edge-01: FacStaff-05, Student-05
- West-Edge-02: FacStaff-06, Student-06, Lab2-01

each one should land in the right range for its vlan. facstaff in 10.9.1.100 and up, student in 10.9.2.100 and up, lab1 in 10.9.4.20 and up, lab2 in 10.9.4.150 and up.

## Saving

`copy run start` on east core, then `File > Save` in packet tracer.

## Wrap Up

the build was quick, the pools took longer than the cli did. the one thing that threw me was FacStaff-01 coming back with `DHCP failed. APIPA is being used.` and a 169.254 address, which looks broken but is not. clicking Static and then DHCP again got it a lease right away. this error only occured with my first use of DHCP, everything worked after that. 

Done!!!

*formatting and creation of this tech doc was made with the assistance of AI