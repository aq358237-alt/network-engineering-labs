# Enterprise Routing and Switching Labs

## Objective
Build and troubleshoot enterprise-style Layer 2 and Layer 3 topologies in network simulators.

## Technologies Practised

### Switching
- VLAN creation and access-port assignment
- 802.1Q trunking and native VLAN concepts
- Inter-VLAN routing
- STP, RSTP, PVST+, and Rapid-PVST+
- Root bridge selection and loop prevention
- EtherChannel with LACP and PAgP
- Port security and Layer 2 protection concepts

### Routing
- IPv4 addressing, VLSM, and summarization
- Static and floating static routes
- OSPF multi-area design and area types
- EIGRP fundamentals and route filtering
- BGP eBGP/iBGP fundamentals and path attributes
- Redistribution and route-policy fundamentals

## Lab Approach
Each topology is built in stages: establish Layer 2 connectivity, configure addressing, enable routing, verify control-plane state, test end-to-end traffic, and introduce controlled faults to practise troubleshooting.

## Verification Commands
Examples used during validation:
- show vlan brief
- show interfaces trunk
- show spanning-tree
- show etherchannel summary
- show ip interface brief
- show ip route
- show ip ospf neighbor
- show ip eigrp neighbors
- show ip bgp summary
- ping and traceroute

The exact commands depend on the platform and feature set available in the simulator.

## Evidence to Add
- [ ] Topology diagrams
- [ ] Sanitized switch and router configurations
- [ ] VLAN and trunk verification
- [ ] STP root/port-role verification
- [ ] EtherChannel negotiation and state
- [ ] Routing protocol neighbour outputs
- [ ] Route-table and end-to-end connectivity tests
- [ ] At least two troubleshooting scenarios with observed outputs

## Troubleshooting Focus
- VLAN mismatch or incorrect access-port assignment
- Trunk allowed-VLAN and native-VLAN mismatch
- STP blocking or unexpected root bridge
- EtherChannel member inconsistency
- Missing routes or incorrect route summarization
- Routing neighbour formation failures
- Incorrect route filtering or redistribution

## Lab Status
This section documents hands-on simulation practice. Project evidence will be added only from verified lab configurations and outputs. These are not production deployments.
