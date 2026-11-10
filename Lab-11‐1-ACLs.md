
in this lab we are going to configure standard and extended named ACLs in packet tracer to control traffic between the networks.

## Connectivity Check

first we are going to make sure everything can reach each other before adding any ACLs.

1. go to `PC5 > Desktop > IP Configuration` and make sure the IP is `192.168.30.10` (the activity has a typo that says 192.169)
2. from the PC command prompts ping PC5, the servers, and `200.200.200.1`
3. test web with `PC1 > Desktop > Web Browser` and go to `192.168.20.201`
4. test mail from the PC1 command prompt with `telnet 192.168.20.200 25`, it should say Open, then `Ctrl + ]` to exit

## Standard ACL

now we are going to block the 192.168.11.0/24 network from reaching PC5 with a standard ACL on R3.

1. on R3 go into the CLI and type `enable` with the password `cisco`
2. configure as so:

```
configure terminal
ip access-list standard STND-1
 deny 192.168.11.0 0.0.0.255
 permit any
 exit
interface serial 0/0/0
 ip access-group STND-1 in
 end
copy running-config startup-config
```

3. verify with `show access-lists` and `show ip interface serial 0/0/0`, it should say `Inbound access list is STND-1`
4. ping PC5 from PC3, this should fail
5. ping PC5 from PC1, this should go through

## Extended ACL

next we are going to block the 192.168.10.0/24 network from reaching the ISP address with an extended ACL on R2.

1. on R2 go into `enable` same as above
2. configure as so:

```
configure terminal
ip access-list extended EXTEND-1
 deny ip 192.168.10.0 0.0.0.255 host 200.200.200.1
 permit ip any any
 exit
interface serial 0/0/0
 ip access-group EXTEND-1 out
 end
copy running-config startup-config
```

3. verify with `show access-lists` and `show ip interface serial 0/0/0`, it should say `Outgoing access list is EXTEND-1`
4. ping `200.200.200.1` from PC1, this should fail
5. ping PC5 and the servers from PC1, these should go through

## Bonus ACLs

for the bonus tasks we did the file server block and web only access, both on R1.

1. on R1 run `show ip interface brief` to find the interfaces, `Serial0/2/0` faces the ISP and `FastEthernet0/0` faces the servers
2. for the file server block, configure as so:

```
configure terminal
ip access-list extended BONUS-FILE
 deny ip 200.200.200.0 0.0.0.255 host 192.168.20.210
 permit ip any any
 exit
interface serial 0/2/0
 ip access-group BONUS-FILE in
 end
```

3. from the ISP CLI `ping 192.168.20.210` should fail with `U.U.U` and `ping 192.168.20.200` should go through
4. for web only access, configure as so:

```
configure terminal
ip access-list extended BONUS-WEB
 permit tcp any host 192.168.20.201 eq 80
 deny ip any host 192.168.20.201
 permit ip any any
 exit
interface fastethernet 0/0
 ip access-group BONUS-WEB out
 end
copy running-config startup-config
```

5. from PC1 `ping 192.168.20.201` should fail and the web browser to `192.168.20.201` should load
6. ping the mail and file servers from PC1 to make sure they still go through

## Troubleshooting

if the web browser comes back with Host Name Unresolved, check the ACL counters on R1.

1. run `show access-lists BONUS-WEB` on R1
2. if the `permit tcp any host 192.168.20.201 eq www` line has 0 matches, the request never made it to the router
3. clear the URL bar on the PC and type just `192.168.20.201` with no spaces, then hit Go
4. run `show access-lists BONUS-WEB` again, the permit tcp line should now have matches

## Check Results

once everything is done hit `Check Results` in the activity window. everything should be green except the VTY section since we skipped it.


Done!!!

formatting and creation of this tech doc was made with the assistance of AI