# Lab 1.1 Simple Network Hardware Lab

*created as a joint project with Alexander Reinsburrow and Cameron Dugger*

## Password Reset SOP

this is the procedure for recovering a switch you are locked out of, done from the console.

1. connect the switch to the workstation and open it in PuTTY
2. disconnect the power cord from the switch and hold down the mode button
3. keep holding the mode button as the power cord is plugged back in, until the SYSTEM LED goes from flashing green to solid green or `switch:` appears in the console
4. `flash_init`
5. `dir flash:`
6. `rename flash:config.text flash:config.old`
7. `boot`
8. answer `no` when the initial configuration prompt appears
9. once the NVRAM message pops up, hit enter to get to `switch>`, then run `enable` for privileged exec mode
10. put the config file back to its original name with `rename flash:config.old flash:config.text`
11. `copy flash:config.text system:running-config`
12. `configure terminal` if you are not already in config mode, then set both passwords:
    - `enable secret (password)`
    - `enable password (password)`
    - the secret is what you enter whenever you run `enable`, the password is for the switch itself
13. exit config mode and run `write memory`

**YOU HAVE SUCCESSFULLY RESET YOUR PASSWORD**