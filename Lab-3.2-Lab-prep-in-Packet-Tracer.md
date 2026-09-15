# Lab 2-2 Mgmt Server

for this lab we added a server to the east core switch on the mgmt vlan, vlan 1, and gave the switch an address on that subnet so it can act as the gateway for it. this one builds on the 10.9.0.0/16 design from lab 2-1.

## Server Placement

start by going to `End Devices > End Devices` and drag a Generic Server, third from the left, over to the left of East-Core-Switch-01.

then go to the server > Desktop > IP Configuration, leave it on Static and enter the following information:

- IP Address 10.9.0.2
- Subnet Mask 255.255.255.0
- Default Gateway 10.9.0.1

packet tracer autofills 255.0.0.0 on any 10.x address so overwrite the mask before you click away.

## Access Port

now we are going to set up the port the server plugs into. click East-Core-Switch-01 and go to the CLI tab.

1. `enable`
2. `configure terminal`
3. `interface fastEthernet 0/3`
4. `switchport mode access`
5. `switchport access vlan 1`
6. `end`

check it with `show interfaces fastEthernet 0/3 switchport`. administrative mode should read static access and access mode vlan should read 1.

## Vlan 1 Interface

next we are going to give the switch itself an address on the mgmt subnet.

1. `configure terminal`
2. `interface vlan 1`
3. `ip address 10.9.0.1 255.255.255.0`
4. `no shutdown`
5. `end`

vlan 1 comes shut down by default so the `no shutdown` is not optional here.

run `show ip interface brief` and there should be five vlan interfaces now instead of four.

## Cabling

connect the server F0 to east core Fa0/3 with a copper straight through. give it about 30 seconds to go green.

## Testing

run `show ip interface brief` on the core again and vlan 1 should be up/up now.

then go to the server > Desktop > Command Prompt and run:

- `ping 10.9.0.1`
- `ping 10.9.1.11`
- `ping 10.9.2.71`

all three should come back. run them twice if the first packet times out.

## Saving

`copy running-config startup-config` on east core, then `File > Save` in packet tracer.

## Wrap Up

short lab compared to 2-1 since most of it was already built. vlan 1 showed up/down after i put the address on it and i thought the `no shutdown` had not taken, but it just does that until something in vlan 1 has a live link, and it went up/up as soon as the server was cabled.
Done!!!

*formatting and creation of this tech doc was made with the assistance of AI