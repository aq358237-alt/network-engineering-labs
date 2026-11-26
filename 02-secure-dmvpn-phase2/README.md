# Secure DMVPN Phase 2 Hub-and-Spoke VPN

## Objective
Build a simulated hub-and-spoke VPN overlay that supports dynamic spoke-to-spoke communication across an IP-routed underlay.

## Technologies
- Multipoint GRE (mGRE)
- NHRP
- DMVPN Phase 2
- IPsec protection using IKEv1 and ESP
- OSPF over the tunnel overlay
- Underlay and overlay troubleshooting

## Design Summary
A hub router and two spoke routers form the DMVPN topology. The routed ISP-style underlay provides NBMA reachability. The mGRE tunnel provides the overlay, while NHRP allows spokes to register their tunnel/NBMA mappings and dynamically resolve remote spokes. IPsec protects tunnel traffic. OSPF exchanges overlay routes, and Phase 2 behaviour allows direct spoke-to-spoke forwarding after resolution.

## Validation Plan
1. Confirm underlay IP reachability between hub and spokes.
2. Verify tunnel interfaces and NHRP registrations.
3. Check IKE and IPsec security associations.
4. Confirm OSPF neighbour state and learned routes.
5. Test hub-to-spoke and spoke-to-spoke connectivity.
6. Inspect NHRP resolution and verify direct spoke path establishment.
7. Test behaviour after clearing or rebuilding relevant tunnel/NHRP state.

## Evidence to Add
- [ ] Topology diagram and addressing plan
- [ ] Sanitized hub and spoke configurations
- [ ] show dmvpn
- [ ] show ip nhrp
- [ ] show crypto isakmp sa
- [ ] show crypto ipsec sa
- [ ] show ip ospf neighbor
- [ ] Ping and traceroute results
- [ ] Troubleshooting notes

## Troubleshooting Focus
- Underlay reachability failure
- NHRP registration or mapping issues
- IKE negotiation and IPsec SA failures
- Tunnel MTU or fragmentation problems
- OSPF adjacency or network-type mismatch
- Spoke-to-spoke traffic continuing through the hub

## Security Note
Never publish pre-shared keys, passwords, private certificates, or other authentication material. Replace sensitive values with clear placeholders in public configuration examples.

## Lab Status
Project design and validation approach documented. Actual configurations and outputs will be added after checking and sanitizing the original lab evidence. This is a simulation project, not a production deployment.
