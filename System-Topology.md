The topology of the network in this project is like:
``` markdown
┌──────┐      ╭─────────────────╮  REST API  ╭─────────────╮
│ Host ├──┐   | Ryu Controller  |<───────────| Application |
└──────┘  |   ╰────────╥────────╯            ╰──────┬──────╯
┌──────┐  |            ║                            | 
│ Host ├──┤   OpenFlow ╠═══════════════════════╗    |              ┌──────────┐
└──────┘  |            ║                       ║    |          ┌───┤ Internet |
┌──────┐  |       ┌────╨────┐           ┌──────╨────┴──────┐   |   └──────────┘
│ Host ├──┼───────┤ Switch  ├───────────┤ Monitor/Firewall ├───┤
└──────┘  |       └─────────┘           └─────────┬────────┘   |   ┌──────────────┐
          |                                       |            └───┤ Local Server |
 ......  ...                                      |                └──────────────┘
          |                                  ╭────┴────╮
┌──────┐  |                                  | Logger  |
│ Host ├──┘                                  ╰─────────╯
└──────┘  
```
where
- **Host**: Host node represents the terminal device in the network.
- **Switch**: Switch node connecta multiple hosts and manage traffic.
- **Monitor/Firewall**: Monitoring or firewall devices for network security and traffic monitoring.
- **Internet** and **Local Server**: Indicates the external Internet and local server.
- **Ryu Controller**: Controller communicates with the switch and monitor through the OpenFlow protocol.
- **Application**: Application sents REST API based information in ryu controller
- **Logger**: Logger records network activity logs (if necessary).
