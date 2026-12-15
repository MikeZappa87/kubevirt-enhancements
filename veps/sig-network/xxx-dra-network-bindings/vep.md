---
title: DRA pod-link attachments for KubeVirt network bindings
vep-number: XXX
creation-date: "2026-12-15"
status: implementable  # Proposed design pending SIG Network review
authors:
  - "@orelmisan"
  - "@MikeZappa87"
owning-sig: sig-network
participating-sigs: []
reviewers: []
approvers: []
feature-gate: DRAPodLinkBindings
stage: alpha
latest-milestone: "v1.11"
milestone:
  alpha: "v1.11"
replaces: []
superseded-by: []
---

# VEP #XXX: DRA pod-link attachments for KubeVirt network bindings

## Overview

This standalone proposal targets Alpha in KubeVirt v1.11. It lets a VM use a DRA-provisioned Linux link in its launcher pod for a secondary guest network. It builds on the existing claim-backed network API and plugin support in [VEP 183](https://github.com/kubevirt/enhancements/blob/main/veps/sig-network/183-dra-network/vep.md).

## Motivation

A driver can deliver a bridgeable link to a launcher pod, but KubeVirt needs to know which link belongs to the allocated device before it can attach the guest. Today an integrator can supply a binding plugin to discover the device and configure the guest, even when the required guest networking is the bridge and TAP that KubeVirt already creates. A shared handoff would let driver authors reuse that setup and give VM owners a claim-backed secondary interface without a placeholder NetworkAttachmentDefinition. [Existing DRA plugin model](https://github.com/kubevirt/enhancements/blob/main/veps/sig-network/183-dra-network/vep.md#network-device-integration)

## Goals

- Let a guest reach a peer on a claim-backed secondary network after cold start, using either built-in bridge or managed TAP.
- Allow administrators to opt individual managed TAP registrations into the pod-link handoff.
- Support existing claims and claims generated from templates. Associate each network with one allocated device through its named request.
- Preserve driver-specific discovery and migration behavior for existing plugin paths.

## Non Goals

- Live migration and hotplug for the new pod-link paths in v1.11, including guest attachment of a device the launcher pod already holds.
- Direct TAP or macvtap attachment. These require a separate contract for device type, connectivity, and QEMU permissions. Existing DRA plugins may continue to implement them.
- PCI passthrough and SR-IOV attachment use a different guest device model and require separate allocation and lifecycle handling.
- Upstream VLANs, IPAM, and DHCP belong to the network administrator or driver. Guest addressing follows the selected binding. A cross-driver MAC or IP assignment protocol is outside this handoff.

Cold start serves workloads that tolerate a planned restart for maintenance. Live migration requires destination allocation, guest identity continuity, and recovery if destination preparation fails. Operators needing uninterrupted maintenance can use a migration-capable binding covered by VEP 183.

## Definition of Users

- VM owners attach a secondary network to a guest.
- Cluster administrators enable the gate and select compatible bindings.
- DRA driver authors provide the pod link and release it after guest shutdown.

## User Stories

- As a VM owner running a restartable workload, I want to reach a peer on the allocated secondary network while continuing to use the pod network for primary traffic.
- As a cluster administrator upgrading a cluster with existing DRA plugins, I want to enable the new binding for selected workloads while the other workloads continue to start and migrate.
- As a driver author provisioning a veth, I need to know when KubeVirt may rename the pod end so I can recover and release the allocation safely.

## Repos

- `kubevirt/kubevirt` owns admission, status, guest attachment, and functional tests.
- `kubevirt/user-guide` documents the driver contract and operator workflow.

## Design

### Driver readiness and identity

The external driver owns provisioning and teardown of the allocated device and its uplink. It prepares a usable link in the launcher pod's network namespace and publishes its name in `ResourceClaim.status.devices[].networkData.interfaceName`. The name identifies a link in that sandbox. An NRI hook is one way to inject the link. Driver deployment and the mechanism used to place the link remain the driver's responsibility.

Virt-controller resolves the claim from the launcher pod. For a direct claim it uses the pod's explicit claim reference. For a template it uses the generated name in `Pod.status.resourceClaimStatuses`. It selects the requested allocation, including a selected prioritized subrequest, and matches its status by driver, pool, and device. Each pod-link request must select exactly one device. Separate named requests can identify separate links, including within a shared claim where supported by the existing claim flow. This cardinality check applies to the pod-link path.

#### Cold start and status

1. Virt-controller resolves the allocation and checks that the current launcher pod UID is a reserved consumer. For Alpha, require an exclusive device attachment to this pod. Wait for driver preparation when allocation or device status is pending.
2. The driver or its runtime integration publishes the interface name after link creation. The administrator must trust the driver to report its own device accurately and restrict claim-status writes accordingly. For this opt-in contract, propose an additional object under the allocated device's existing opaque status data, keyed by `network.kubevirt.io/podLink`. It contains the launcher pod UID, the Linux network namespace cookie encoded as a decimal string, and the link's interface index. The driver publishes these values and the interface name together. It owns the link through handoff and must republish on sandbox replacement. This adds a driver interoperability requirement that needs validation with a public driver.
3. Virt-controller records the original link name in `podInterfaceName` and conveys the matching preparation fields to virt-handler in controller-owned, launcher-scoped state. Only trusted components may write this handoff. Virt-handler compares the pod UID, allocation identity, namespace cookie, link index, and input name with the current sandbox before changing any link. Repeat these checks on retry. A replacement sandbox can reuse a pod UID and interface name. This design avoids granting node components cluster-wide claim read access.
4. For opted-in interfaces, publish `pod-status` after node-side link verification, `domain` on domain attachment, and `guest-agent` when the agent reports the guest interface. Preserve other status sources during reconciliation. None of these signals promises a DHCP lease.

For a missing link or stale preparation record, hold startup, retry with backoff, and expose the network, claim, request, and waiting reason in a VMI event. For invalid cardinality, incompatible link type, or a name collision, surface a configuration error and leave the namespace untouched. Reevaluate when the inputs change.

### Interface name collisions

The launcher pod network namespace is the uniqueness boundary. The selected devices for two interfaces can report the same name through separate requests in one claim or through separate claims. In either case, reject the configuration before handing off to virt-handler. Include both VMI network names and their claim/request references in the error. Identical names in separate launcher namespaces are valid.

Resolve and validate all selected inputs before starting node-side network mutations. Check each input against the primary and reserved links and against the names KubeVirt will create for every attachment. Distinct input names can still collide after bridge, renamed-link, dummy, or TAP names are derived. In the target namespace, allow existing setup artifacts on retry only when they are verified to belong to the same attachment. Check link ownership separately from name uniqueness so stale claim status cannot select an unrelated interface.

### Binding behavior

| Binding | Driver supplies | KubeVirt configures |
| --- | --- | --- |
| Built-in bridge | Bridgeable pod link | Linux bridge and guest TAP, with existing bridge DHCP behavior when the input link has applicable IP configuration |
| `managedTap` | Bridgeable pod link | Linux bridge and guest TAP |

### Handoff and teardown

The DRA driver owns the provisioned link and its uplink. KubeVirt owns guest attachment and the bridge, TAP, and dummy it creates. With bridge or managed TAP, KubeVirt renames the pod end of the driver-provided link and places a dummy at the original name. This happens in the existing launcher sandbox. The claim and request stay the same.

The driver must retain enough information to identify and remove its provisioned link after the handoff. For a veth pair, a driver can track the host-side peer and verify ownership before deleting it. Deleting that peer also removes the renamed pod-side link. The original name may point to KubeVirt's dummy after setup, so the driver must use ownership information during teardown.

The driver's peer checks protect its own recovery and teardown. Before using a reported name, KubeVirt still needs to establish that the report applies to the current launcher sandbox and that the selected link is safe to attach. KubeVirt owns collision handling and cleanup of its own setup artifacts. Before the first rename, checkpoint the verified link index, namespace identity, original name, and planned names in pod-scoped setup state. On retry, resume only if the namespace and link identity still match and existing bridge membership agrees with the checkpoint. Stop on an unexpected occupant. Discard the checkpoint with its sandbox.

The prototype derives the KubeVirt-created TAP name from the VMI network name, independently of the driver-supplied link name. Its bridge and managed TAP paths limit the input name to 11 bytes to fit generated link names. Retain the 11-byte bound in Alpha and surface it in the configuration error.

Guest addressing follows the binding and the attached network. A guest can use upstream DHCP where available or configure its own address. The prototype reads the claim's interface name and does not use `networkData.ips` as guest IP configuration.

For v1.11, propose cold-start support for the new paths under the separate, disabled-by-default Alpha gate. Report `LiveMigratable=False` with a pod-link-specific reason, including for template claims. A drain using live-migration eviction cannot move these VMIs automatically. Operators must arrange shutdown and restart for planned maintenance. Enforce the scope in migration eligibility and network change handling so a pod-link VMI does not begin unsupported live migration or network hotplug. The prototype's startup and wiring code does not establish these safeguards by itself. Existing plugin-based migration remains governed by VEP 183 and the binding's migration capabilities.

Adding a DRA interface that requires a new allocation requires a new launcher pod in this design. The ResourceClaim device request spec is immutable, and the running launcher pod cannot add a claim reference in place. Supporting new allocations for an already running launcher pod would require coordination with upstream Kubernetes DRA on the claim and pod lifecycle. Attaching a device already allocated to the launcher pod is a separate case that requires KubeVirt guest hotplug and teardown support. Both cases are outside the v1.11 scope.

## API Examples

An administrator deploys a compatible DRA driver and DeviceClass and enables the proposed Alpha gate `DRAPodLinkBindings` alongside `NetworkDevicesWithDRA`. A VM owner creates a claim or template with a named network device request, then references the request under the VM's network. The example shows the relevant fields under `VirtualMachine.spec.template.spec` and assumes a `ResourceClaimTemplate` named `network-claim-template` with a request named `net`.

```yaml
resourceClaims:
  - name: network
    resourceClaimTemplateName: network-claim-template
domain:
  devices:
    interfaces:
      - name: default
        masquerade: {}
      - name: secondary
        bridge: {}
networks:
  - name: default
    pod: {}
  - name: secondary
    resourceClaim:
      claimName: network
      requestName: net
```

For managed TAP, the administrator registers a binding under `KubeVirt.spec.configuration.network.binding` with `domainAttachmentType: managedTap` and a proposed optional boolean `draPodLink: true`. An omitted or false value retains the existing plugin path, even when the cluster gate is on. Validate the opt-in only for managed TAP registrations. Cluster administrators can create a distinct registration for opt-in workloads. The VM owner replaces `bridge: {}` with `binding.name` set to that registration name. Existing claim reference and source validation rules continue to apply.

Managed TAP registration under `KubeVirt.spec.configuration.network`

```yaml
binding:
  secondary-pod-link:
    domainAttachmentType: managedTap
    draPodLink: true
```

The corresponding interface selects `binding: {name: secondary-pod-link}`. An ordinary managed TAP registration can coexist with this one.

## Alternatives

A VEP 183 binding plugin can consume driver metadata and configure a guest interface. That works for a driver with a custom backend. For a bridgeable link it leaves the plugin responsible for coordinating namespace changes, guest attachment, and recovery with KubeVirt's existing setup.

A smaller extension could expose just the pod interface name through device metadata. A replacement sandbox can contain an unrelated interface with the same name. The proposed handoff carries sandbox and device identity so the node can reject stale information before renaming a link.

## Does it belong to core KubeVirt?

The driver owns link provisioning. Admission of a claim-backed built-in bridge, the timing of virt-handler's first network mutation, and the VMI's migration eligibility are KubeVirt responsibilities. A domain hook can change the guest interface definition but cannot by itself make those three lifecycle decisions atomic with network setup. Keep the driver and runtime integration external. Existing binding plugins remain the extension point for backends that configure their own guest attachment.

## Scalability

The prototype performs at most one ResourceClaim GET per distinct claim per pre-start controller reconciliation. With N simultaneously starting VMIs, C distinct claims per VMI, and R attempts, budget up to N × C × R GETs. For example, 100 starts with two claims and three attempts yield up to 600 GETs. This is a sizing estimate. The driver publishes preparation on setup or sandbox replacement. Reuse the existing pod/VMI watches and rate-limited retry queue. The proposed handoff adds no cluster-wide claim list/watch or periodic lookup for running VMIs. Measure queue delay, GET volume, and status writes during a burst and delayed driver preparation.

## Update/Rollback Compatibility

Keep the Alpha gate off during rolling upgrades. Running VMs retain their launch-time binding. Existing plugin registrations default to their current discovery behavior. Gate enablement requires compatible virt-api, virt-controller, virt-handler, and virt-launcher versions. An older node returning to service must be excluded from pod-link starts until it advertises a compatible handler. Verify this check during version-skew testing.

Disabling the gate rejects new opt-in starts. Allow updates unrelated to the binding, shutdown, and cleanup of existing attachments using their launch-time state. A stopped VM must select a supported binding or wait for re-enablement before restarting. Existing plugin-based migration retains its current eligibility. KubeVirt does not support cluster version rollback.

## Functional Testing Approach

For pod-link Alpha, extend the public test driver to create a veth connected to a controlled secondary network. Boot guests with built-in bridge and opted-in managed TAP, verify static peer reachability and guest DHCP, then stop and recreate the VMI. Check that the new guest can obtain and use the allocation. Run existing plugin migration and connectivity coverage with both gate settings.

Use unit tests for reference resolution, name collisions, status transitions, admission, and migration eligibility. Use Linux namespace integration tests for a stale record across sandbox replacement, an unrelated link under the old name, and interruption after rename. Each failure case must leave unrelated links untouched. Track repeated CI runs for flaky behavior.

## Implementation History

- 2026-12-15: Standalone design drafted for SIG Network review. The prototype includes gate checks for bridge admission and controller claim lookup.

## Graduation Requirements

### Alpha

- Deliver built-in bridge and explicitly opted-in managed TAP with a disabled-by-default gate. Demonstrate that existing DRA plugin registrations still start without pod-link status and retain their migration behavior.
- Demonstrate both bindings reaching a secondary peer. Verify guest DHCP against the fixture and run the existing DRA plugin migration tests. Verify unsupported pod-link migration and hotplug are rejected.
- Replace a launcher sandbox, leave a stale status record, and place an unrelated link under the original name. Verify startup waits, the unrelated link remains untouched, and startup succeeds after correct publication. Interrupt setup after rename and verify retry and cleanup.
- Publish driver prerequisites, status and event examples, and rolling upgrade and gate-disable behavior in the user guide.

### Beta

Beta timing is unassigned. Validate interoperability with a public driver, close Alpha recovery gaps, and publish operator documentation before enabling the gate by default.

#### On-By-Default Readiness

Before enabling pod-link by default, resolve driver interoperability and sandbox identity validation, demonstrate safe skew and gate disablement, document observable startup failures, and obtain a sustained passing signal for recovery and existing plugin regression tests.

### GA

GA timing is unassigned. Demonstrate a compatible upgrade from Beta, close outstanding functional and security issues, and retire the feature gate.
