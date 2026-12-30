+++
title = "Data Center"
description = "Build and run EVPN-VXLAN data center fabrics from a short description of switches, links, servers and tenants, across vendors, with live state and checks before every change."
weight = 4

[extra.screenshot]
src = "images/use-cases/data-center.png"
alt = "DORSI overview showing a 3-stage fabric of seven switches from four vendors, with all twelve fabric links and eight servers reported up."
caption = "A fabric of Nokia, Cisco, Juniper and Arista switches in the DORSI web UI, drawn with the live state of every link."
width = 3380
height = 2156
+++

Data center networks are built as IP fabrics: a Clos of leaf and spine switches
with an EVPN-VXLAN overlay that carries the tenants' networks. The design is
regular, but the configuration behind it is large and full of numbers that must
agree across switches. StratoWeave's reference implementation for this use case,
the **[Data center ORchestration Sample for IP fabrics](https://github.com/stratoweave/dorsi) (DORSI)**,
shows how to model a fabric once and let layered transforms derive and keep the
configuration of every switch.

{{<demo_cta href="/demo/dorsi/" note="Runs in your browser on data captured from a four-vendor lab — nothing to install. Includes a guided tour." />}}

## Describe the fabric, not the switches

Name the switches with an id and a role, the links between them, the servers
and their ports, and the tenants with their networks and VRFs. DORSI derives
the rest: loopbacks, link addresses, AS numbers, eBGP on every link with BFD
where the switch has it, VNIs, route targets, VLANs, and the LAGs and ethernet
segments of dual-homed servers. The same model covers 3-stage and 5-stage fabrics, bridged and routed
networks.

## Mix vendors in one fabric

The fabric model stays the same whichever switches you buy. Per-switch
transforms turn it into the configuration each switch needs, and a device layer
per vendor speaks its model over NETCONF: native YANG for Nokia SR Linux and
Cisco NX-OS, Junos YANG for Juniper, OpenConfig with Arista's own models for
Arista EOS. One fabric can combine all four, and traffic crosses between them
over the same overlay.

## Check before every change

DORSI validates the whole fabric before it touches a switch. A change that
would clash, such as two networks on one VLAN of a leaf, is refused with every
problem listed, and no switch is changed. A valid change goes out to only the
switches it affects.

## See the fabric as it runs

Each transform subscribes to the state of what it configured: the interfaces
and eBGP session of every link, LLDP neighbors to check the cabling, the
networks and LAGs on each leaf. The web UI draws the fabric with this state and
lists its problems. When someone changes a switch by hand, DORSI notices the
drift and puts the configuration back.
