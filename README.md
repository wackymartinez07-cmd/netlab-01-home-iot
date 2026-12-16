# Home IoT: a controller, not the whole house

A household needs a sensor to reach its hub without giving it access to family computers. PC2 stands in for a sensor. It can initiate TCP/80 to the hub; ACL 101 drops its other routed IPv4 traffic as it enters R1 on G0/0.20.

**Observed outcome.** PC2 and PC1 both retrieved `netlab-01-SRV1`. PC2 received zero of four echo replies from PC1. R1 reached PC1, ruling out an offline family endpoint. The same controls passed after reopening.

[NIST’s home IoT project](https://www.nccoe.nist.gov/projects/securing-home-iot-devices-using-mud) motivates limiting a device to its intended communications. This is a static policy, not Manufacturer Usage Description (MUD) discovery or enforcement.

## Reading the topology

![PC1 is the family computer (VLAN 10), PC2 the sensor (20), and SRV1 the controller (30). SW1 G0/1 carries all three tags to R1; VLAN 1 is native.](evidence/topology.png)

PC1 is the family computer (VLAN 10), PC2 the sensor (20), and SRV1 the controller (30). SW1 G0/1 carries all three tags to R1; VLAN 1 is native.

G = GigabitEthernet; F = FastEthernet. Hosts use F0. The address table describes the checked-in intent.

| Device | IPv4 interfaces (CIDR) | Gateway |
|---|---|---|
| R1 | G0/0.10 10.1.10.1/24; G0/0.20 10.1.20.1/24; G0/0.30 10.1.30.1/24 | — |
| PC1 | F0 10.1.10.11/24 | 10.1.10.1 |
| PC2 | F0 10.1.20.11/24 | 10.1.20.1 |
| SRV1 | F0 10.1.30.10/24 | 10.1.30.1 |

| Endpoint | Peer | Cable |
|---|---|---|
| R1 G0/0 | SW1 G0/1 | straight |
| SW1 F0/1 | PC1 F0 | straight |
| SW1 F0/2 | PC2 F0 | straight |
| SW1 F0/3 | SRV1 F0 | straight |

## Rebuild offline

Use Python 3.11+, Git and [uv](https://docs.astral.sh/uv/guides/tools/). Run from this repository. The first build downloads the isolated Python 3.13 / Ansible Core 2.19.5 tool environment if needed. Python derives the address plan with strict IPv4 network arithmetic. Ansible writes a native PTBuilder plan on localhost. It never connects to simulated devices.

```sh
set -e
python3 lab.py build
before=$(sha256sum build/plan.json)
python3 lab.py build  # localhost recap: changed=0
test "$before" = "$(sha256sum build/plan.json)"
python3 lab.py check build/plan.json
python3 -m unittest -q test_lab
sha256sum build/plan.json lab.pkt
```

Compare both hashes with [the captured results](evidence/results.json). A failed build is not deployable. Editing `intent.json` changes the rendered design, not the included Packet Tracer snapshot; regenerate addresses in the probes if you renumber it.

## Replay in Packet Tracer

Use Packet Tracer 9.0.1.0858 with the [PTBuilder MCP](https://github.com/mats2208/mcp-packet-tracer). The blocks below show tool names and JSON arguments, not shell commands. To inspect the saved network, open `lab.pkt` in a dedicated session, run `pt_fast_forward {}` in Realtime and skip directly to the baseline probes. Do **not** reconfigure the saved network first.

1. Before building from scratch, check `pt_bridge_status`, `pt_query_topology`, `pt_project_metadata`, `pt_canvas_info` and the visible canvas. Use a dedicated blank project; preserve it with `pt_save_project` in a new directory, overwrite disabled. Never replace someone else's work. Deploy one lab at a time.
2. Set `plan_json` to the complete UTF-8 **string** read from `build/plan.json`. Pass that same argument to `pt_validate_plan`, then `pt_generate_configs` and finally `pt_live_deploy`. Stop on errors, rejected commands or mismatched counts (5 devices, 4 links). Advance time with `pt_fast_forward {}`. On failure correct the input and rebuild from the clean baseline, not a partial deployment.
3. Set up the services below only after a new deployment.

```text
pt_server_http {"device":"SRV1","enable":true,"pages":{"index.html":"<html><body>netlab-01-SRV1</body></html>"}}
```

4. Compare `pt_export_topology {}` with the port table, `pt_diff` with that same `plan_json`, and `pt_health_check {}` with the recorded checks. Ignore only the implicit power object and unnumbered layer-2 ports (including the physical router trunk; its tagged subinterfaces own the addresses). Expect no duplicate IPs or failed physical links.

### Baseline probes

```text
pt_read_vlans {"switch":"SW1"}
pt_read_acl {"device":"R1"}
pt_web_browser {"device":"PC2","url":"http://10.1.30.10"}
pt_verify_connectivity {"from_device":"PC2","to_ip":"10.1.10.11"}
pt_verify_connectivity {"from_device":"R1","to_ip":"10.1.10.11"}
pt_web_browser {"device":"PC1","url":"http://10.1.30.10"}
pt_read_routes {"device":"R1"}
pt_cli {"device":"SW1","commands":["enable","show interfaces trunk"]}
```

Compare PC2’s web success with its failed ping to PC1. Check the two ACL entries and inbound binding on G0/0.20 before interpreting the loss. R1 must reach PC1 as a control. No link shutdown is necessary.

### Rebuild the editable diagram

The saved project already contains the homeowner’s story, the traffic matrix and the three role cards. On a **fresh deployment only**, load [presentation.json](presentation.json). Pass its `description` to `pt_project_metadata`, then pass each object in `notes` directly to `pt_add_note` in order. Keep the HTML intact. These are native notes, not a background image. If you renumber, update the notes and probes too.

Layout inspiration: [role labels](https://github.com/CodeNinja585/campus-intervlan-network/blob/HEAD/artifacts/topology/Network_Topology.png) and [traffic flows](https://github.com/dretcanu/enterprise-campus-network-design/blob/HEAD/diagrams/nat-routing-flow.png).

### Persistence and scope

After all normal checks pass, call `pt_cli` with `commands=["enable","write memory"]` on R1, SW1. Require IOS confirmation. Save with `pt_save_project(filename="lab.pkt", directory=<new absolute directory>, overwrite=false)`, check its nonzero size, then `pt_open_project(path=<absolute saved file>)`. Advance time, repeat the inventory and normal probes without setup, and capture `pt_screenshot(filename="netlab-01-home-iot")`. Verify project identity before restoring the clean baseline.

[Evidence by phase](evidence/results.json) includes the observed HTTP bodies, control-plane readings and artifact hashes. A tool success flag alone is not an application test. A PC models the sensor. The network does not test firmware, device identity, IPv6, or peer traffic within a VLAN.
