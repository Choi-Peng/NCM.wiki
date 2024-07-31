# Basic

- URL used for APIs in this project
  ```
  http://<controllerIP>:<controllerPort>/<field>/<devices>/<deviceID>/<name>
  ```
- Structure
  ```markdown
  127.0.0.1:8080
  ├─topo                 # topology of net
  │ ├─switches           # GET all switches
  │ │ └─<dpid>           # GET specified switches
  │ ├─hosts              # GET all hosts
  │ │ └─<dpid>           # GET hosts connected to a switch
  │ └─links              # GET all links between switches
  │   └─<dpid>           # GET links of specified switch
  │     └─<portNum>      # GET link of specified port in a switch
  ├─rate                 # port data rate
  │ └─switches           # GET, PUT all port rates for all switches
  │   └─<dpid>           # GET, PUT all port rates for specified switches
  │     └─<portNum>      # GET, PUT specified port rate
  └─flow                 # flow table
    ├─switches           # GET, DELETE all flow tables for all switches
    | └─<dpid>           # GET, PUT, DELETE all flow tables for specified switch
    |   └─<tableID>      # GET, PUT, DELETE specified flow table
    └─deleted            # GET, DELETE deleted flow rules
      └─<dpid>           # GET, DELETE deleted flow rules
        └─<tableID>      # GET, DELETE deleted flow rules
  ```

# topo
## switches
get all the switches
``` cmd
GET /topo/switches
```

get the switch
``` cmd
GET /topo/switches/<dpid>
```

GET method output in JSON format
``` json
[
  {
    "dpid": "<dpid>",
    "ports": [
      {
        "dpid": "<dpid>",
        "port_no": "<portNum>",
        "hw_addr": "<macAddr>",
        "name": "<portName>"
      }
    ]
  }
]
```

## hosts
get all the hosts
``` cmd
GET /topo/hosts
```

get hosts connected to the switch
``` cmd
GET /topo/hosts/<dpid>
```

GET method output in JSON format
``` json
[
  {
    "mac": "<macAddr>",
    "ipv4": ["<ipv4Addr>"],
    "ipv6": ["<ipv6Addr>"],
    "port": {
      "dpid": "<dpid>",
      "port_no": "<portNum>",
      "hw_addr": "<macAddr>",
      "name": "<portName>"
    }
  }
]
```

## links (not realized yet)
get all links
``` cmd
GET /topo/links
```

get links of the switch
``` cmd
GET /topo/links/<dpid>
```

get link of specified port in a switch
``` cmd
GET /topo/links/<dpid>/<portNum>
```

GET method output in JSON format
``` json
[
  {
    "src": {
      "dpid": "<dpid>",
      "port_no": "<portNum>",
      "hw_addr": "<macAddr>",
      "name": "<portName>"
    },
    "dst": {
      "dpid": "<dpid>",
      "port_no": "<portNum>",
      "hw_addr": "<macAddr>",
      "name": "<portName>"
    }
  }
]
```

# rate 
## switches
### GET 
get all port rate
``` cmd
GET /rate/switches
```

get port rate in the switch
``` cmd
GET /rate/switches/<dpid>
```

get port rate for the port
``` cmd
GET /rate/switches/<dpid>/<portNum>
```

GET method output in JSON format
``` json
[
  {
    "dpid": "<dpid>",
    "ports": [
      {
        "port_no": "<portNum>",
        "name": "<portName>",
        "rate": "<rate>",
        "burst": "<burst>"
      }
    ]
  }
]
```

### PUT
set prot rate for all ports
``` cmd
PUT -d '{"rate": <rate>, "burst": <burst>}' /rate/switches
```

set port rate for the switch
``` cmd
PUT -d '{"rate": <rate>, "burst": <burst>}' /rate/switches/<dpid>
```

set port rate for the port
``` cmd
PUT -d '{"rate": <rate>, "burst": <burst>}' /rate/switches/<dpid>/<portNum>
```

# flow 
## switches
### GET
get all flow rules
``` cmd
GET /flow/switches
```

get flow rules in the switch
``` cmd
GET /flow/switches/<dpid>
```

get flow rules in the flow table for the switch
``` cmd
GET /flow/switches/<dpid>/<tableID>
```

GET method output in JSON format
``` json
{
  "<dpid>": [
    {
      "cookie": "<cookie>",
      "duration": "<durationSec>",
      "table": "<tableID>",
      "n_packets": "<packetCount>",
      "n_bytes": "<byteCount>",
      "idle_age": "<idleAge>",
      "priority": "<priority>",
      "<matchType>": "matchValue",
      "actions": "<actions>"
    }
  ]
}
```

### PUT 
> The priority for putting rules should be lower than 65535.  
> Hint: To delete (or block) a rule, just adding a rule with 
> `cookie=0xf`, `priority=65535` and leaving the action black. 
> Then you can DELETE the rule with `cookie=0xf` to recover 
> the normal actions.

set default flows for the system
``` cmd
PUT /flow/switches
```

set flow rules for the switch
``` cmd
PUT -d '"cookie":"<cookie>","table": <tableID>, "priority": <priority>, "match": {"<matchType>": "matchValue"}, "actions": ["<actions>"]' /flow/switches/<dpid>
```

set flow rules for the routing table
``` cmd
PUT -d '"cookie":"<cookie>","priority": <priority>, "match": {"<matchType>": "matchValue"}, "actions": ["<actions>"]' /flow/switches/<dpid>/<tableID>
```

`<matchType>`: `ip,nw_dst`, `dl_src`, `dl_dst`...  
`<actions>`: `output:<portNum>`, `goto_table:<tableID>`

### DELETE 
> The DELETE method realized by leaving the action blank
> This rule uses the highest priority (65535)

delete (block) all flow rules
``` cmd
DELETE /flow/switches
```

delete (block) flow rules for the switch
``` cmd
DELETE /flow/switches/<dpid>
```

delete (block) flow rules for the routing table
``` cmd
DELETE /flow/switches/<dpid>/<tableID>
```

## deleted
### GET 
get all deleted flow rules
``` cmd
GET /flow/deleted
```

get deleted flow rules for the switch
``` cmd
GET /flow/deleted/<dpid>
```

get deleted flow rules for the routing table
``` cmd
GET /flow/deleted/<dpid>/<tableID>
```

GET method output in JSON format
``` json
{
  "<dpid>": [
    {
      "cookie": "0xf",
      "duration": "<durationSec>",
      "table": "<tableID>",
      "n_packets": "<packetCount>",
      "n_bytes": "<byteCount>",
      "idle_age": "<idleAge>",
      "priority": "65535",
      "<matchType>": "matchValue",
      "actions": "<actions>"
    }
  ]
}
```

### DELETE
> Recovery the deleted flow rules.

recovery all flow rules
``` cmd
DELETE /flow/deleted
```

recovery flow rules for the switch
``` cmd
DELETE /flow/deleted/<dpid>
```

recovery flow rules for the routing table
``` cmd
DELETE /flow/deleted/<dpid>/<tableID>
```