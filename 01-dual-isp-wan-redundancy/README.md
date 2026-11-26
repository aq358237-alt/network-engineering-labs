# Dual-ISP Enterprise WAN Redundancy

## Objective
Design a simulated enterprise edge with two ISP paths and automatic recovery when the preferred path becomes unavailable.

## Technologies
- eBGP to two simulated ISP autonomous systems
- iBGP between enterprise edge routers
- OSPF for internal reachability
- BGP Local Preference for outbound path preference
- IP SLA and object tracking
- Tracked static default routes and route withdrawal/restoration
- Prefix filtering to prevent unintended route feedback

## Design Summary
The lab uses two ISP connections to provide primary and backup WAN paths. BGP policy prefers ISP 1 under normal conditions, while ISP 2 remains available as an alternate. IP SLA probes monitor reachability beyond the local interface; object tracking ties probe status to the preferred default route. When the monitored path fails, the tracked route is removed and routing reconverges through the alternate ISP. When reachability returns, the preferred path is restored.

## Validation Plan
1. Confirm both eBGP sessions and expected BGP routes.
2. Verify internal OSPF reachability and edge-to-edge iBGP.
3. Inspect the routing table and confirm the preferred default path.
4. Simulate loss of the monitored ISP path while keeping the local interface up.
5. Verify the tracking state and route change.
6. Test end-to-end reachability through the backup path.
7. Restore the primary path and verify failback.

## Evidence to Add
- [ ] Topology diagram
- [ ] Sanitized configurations for enterprise edge and ISP routers
- [ ] show ip bgp summary
- [ ] show ip route
- [ ] show ip route 0.0.0.0
- [ ] show track and IP SLA statistics
- [ ] Before/during/after failover test results
- [ ] Troubleshooting notes

## Troubleshooting Focus
- BGP session established but expected route missing
- Incorrect next-hop reachability
- Local Preference or route-map policy not applied
- IP SLA probe target incorrectly selected
- Object tracking not linked to the intended route
- Default-route feedback or unexpected route propagation

## Lab Status
Project design and test approach documented. Device configurations, screenshots, and command outputs will be added after review of the original lab files. This is a simulation project, not a production deployment.
