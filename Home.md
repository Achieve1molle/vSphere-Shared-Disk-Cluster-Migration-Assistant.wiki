Welcome to the vSphere-Shared-Disk-Cluster-Migration-Assistant wiki!

# vSphere Shared-Disk Cluster Migration Assistant Wiki

## 1. Overview

The vSphere Shared-Disk Cluster Migration Assistant is a two-phase PowerShell WPF toolkit for cold cross-vCenter migration of VM pairs that use shared Multi-writer VMDKs. The workflow is application-neutral. It can support a validated clustered database, file service, middleware platform, or other guest-cluster design when the application and destination storage platform support the selected shared-disk model.

Phase I discovers and validates the source pair, exports a checksum-protected manifest, and detaches only the Secondary shared virtual-disk devices. Phase II verifies the evidence, maps shared VMDKs through the destination Primary, restores missing Multi-writer, reconstructs the Secondary, and produces final compliance evidence.

## 2. Architecture and wire flow

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Cloud Administrator
    participant Owner as Application or Database Owner
    participant P1 as Phase I v1.2.0
    participant Source as Source vCenter
    participant Evidence as Phase I Evidence
    participant Migration as Cold Cross-vCenter Migration
    participant Target as Destination vCenter
    participant P2 as Phase II v2.2.0
    participant Output as Final Evidence

    Owner->>Admin: Clustered workload is quiesced
    Admin->>P1: Launch Phase I
    P1->>Source: Resolve exact Primary and Secondary VMs
    P1->>Source: Read VM, controller, disk, snapshot, CBT, and backing state
    Source-->>P1: Authoritative inventory
    P1->>P1: Correlate shared disks and validate
    P1->>Evidence: Write manifest, checksum, CSVs, and validation
    Admin->>P1: Type Secondary detach confirmation
    P1->>Source: Remove shared virtual devices only
    Source-->>P1: Detach task result
    P1->>Evidence: Write applied changes and post-change validation
    Admin->>Migration: Migrate Primary first
    Migration->>Target: Primary with all shared VMDKs
    Admin->>Migration: Migrate Secondary second
    Migration->>Target: Secondary with private VMDKs only
    Admin->>P2: Launch Phase II and import manifest
    P2->>Evidence: Verify checksum and Phase I success
    P2->>Target: Discover pair and map destination backings
    alt Multi-writer missing on Primary
        P2->>Target: Restore Multi-writer on manifest-identified disks
        Target-->>P2: Primary preparation result
    else Primary already compliant
        P2->>P2: No Primary edit required
    end
    Admin->>P2: Type reconstruction confirmation
    P2->>Target: Attach existing backings to Secondary
    Target-->>P2: Reconstruction task result
    P2->>Target: Re-query and validate final topology
    P2->>Output: Final validation and mappings
    Output-->>Admin: PASS - Ready for controlled Primary power-on
```

## 3. Design principles

### Manifest authority

The Phase I manifest records VM identity, controller topology, every disk, shared-disk correlations, original SCSI nodes, paths, UUIDs, capacities, disk modes, and sharing state. Phase II does not infer shared disks from labels alone.

### Powered-off changes

Both VMs must remain powered off during detach, Primary preparation, and Secondary reconstruction. The utilities do not perform guest shutdown or VM power-on.

### No backing-file operation

Detach and reconstruction operate on virtual devices. `FileOperation` remains unset. The tools do not create, convert, move, or delete VMDKs.

### Application neutrality

The tools validate vSphere configuration, not product-specific cluster health. Guest-cluster, database, quorum, application, and data-integrity checks remain owner-controlled.

## 4. Roles

### Cloud administrator

- Runs both utilities.
- Coordinates migration and evidence handoff.
- Reviews mappings and typed confirmations.
- Preserves evidence folders.
- Powers on VMs only after approval.

### Application, database, or cluster owner

- Validates pre-change workload and cluster health.
- Controls product-specific shutdown and startup order.
- Confirms shared-device discovery and data integrity.
- Approves service restoration.

### Operating-system, storage, and virtualization teams

- Validate device rules, multipathing, storage support, and vSphere compatibility.
- Review ambiguous mappings, locks, reservations, or backing discrepancies.

## 5. Phase I

### Launch

```powershell
cd C:\Script
.\vSphere_Shared_Disk_Cluster_Migration_Assistant_Phase_I_Final_v1.2.0.ps1
```

### Discovery scope

- vCenter identity and connected account
- VM identifiers, placement, power, and connection state
- Snapshot, consolidation, and CBT state
- SCSI controller type, key, bus, and bus sharing
- Complete private and shared disk inventory
- Controller key, bus, unit number, and SCSI node
- Canonical VMDK path and datastore identity
- Backing UUID, content ID, and capacity
- Disk mode, sharing, provisioning, and storage policy

### Shared-disk correlation

Each Secondary Multi-writer disk must correlate to exactly one Primary disk by:

1. Canonical backing identity, or
2. Backing UUID and capacity

Label and capacity alone are not authoritative.

### Validation gates

Blocking examples include:

- Powered-on or disconnected VM
- Snapshot or consolidation requirement
- Unsupported CBT condition
- RDM or unsupported backing type
- Duplicate SCSI node
- Missing or ambiguous shared-disk correlation
- Configuration drift after manifest capture

### Controlled detach

1. Refresh live inventory.
2. Rerun validation.
3. Preview exact Secondary devices.
4. Type `DETACH SHARED DISKS FROM <SECONDARY_VM_NAME>`.
5. Submit one reconfiguration task.
6. Remove virtual devices only.
7. Keep `FileOperation` unset.
8. Verify the Primary and all private disks remain unchanged.

Required result:

```text
PASS: READY FOR COLD MIGRATION
```

## 6. Migration hold points

### Primary

- Migrate first with all disks.
- Keep powered off.
- Record destination backing paths and UUIDs.
- Do not assume Multi-writer was preserved.

### Secondary

- Migrate second with private disks only.
- Keep powered off.
- Confirm controller topology remains available.
- Do not manually attach shared disks.

## 7. Phase II

### Launch

```powershell
cd C:\Script
.\vSphere_Shared_Disk_Cluster_Migration_Assistant_Phase_II_Final_v2.2.0.ps1
```

### Evidence verification

Phase II verifies:

- Manifest schema
- SHA-256 companion file
- Phase I validation status
- Applied detach evidence
- Post-change validation when available

### Mapping

Each original shared disk maps through the destination Primary by:

1. UUID plus capacity
2. VMDK base name plus capacity as a controlled fallback

Ambiguous mapping is blocking.

### Primary preparation

When a mapped disk was Multi-writer in Phase I but is not Multi-writer on the destination Primary, Phase II reports `PreparationRequired`. The controlled preparation:

- Edits only manifest-identified shared disks
- Sets `sharingMultiWriter`
- Preserves path, key, controller, unit number, capacity, and disk mode
- Keeps `FileOperation` unset
- Re-queries and validates the Primary

### Secondary reconstruction

Phase II:

- Uses a unique temporary negative key per added device
- Uses the live Secondary controller key
- Restores the original unit number
- References the existing destination VMDK
- Sets `independent_persistent`
- Sets `sharingMultiWriter`
- Keeps `FileOperation` unset

### Final validation

The final comparison requires:

- Both VMs powered off
- Exactly one Primary and one Secondary match per shared disk
- Exact canonical path and backing identity
- Matching UUID and capacity
- Multi-writer on both devices
- `independent_persistent` on the Secondary
- Original Secondary SCSI node restored

Required result:

```text
PASS: READY FOR CONTROLLED PRIMARY POWER-ON
```

## 8. Evidence reference

### Phase I

| Artifact | Purpose |
|---|---|
| `SharedDiskMigrationManifest.json` | Authoritative source contract |
| `SharedDiskMigrationManifest.sha256` | Integrity verification |
| `DiskInventory.csv` | Complete reviewable disk inventory |
| `SharedDiskCorrelation.csv` | Shared-backing relationships |
| `AppliedChanges.json` | Detach task evidence |
| `PostChange-Validation.json` | Readiness for cold migration |

### Phase II

| Artifact | Purpose |
|---|---|
| `Destination-PreReconstruction-Validation.json` | Readiness and preparation findings |
| `Destination-Primary-Preparation-Applied.json` | Multi-writer restoration evidence when required |
| `Destination-Reconstruction-Applied.json` | Secondary reconstruction evidence |
| `Destination-Final-Validation.json` | Authoritative final result |
| `Destination-Final-Mappings.csv` | Per-disk compliance record |

## 9. Final compliance fields

A compliant row in `Destination-Final-Mappings.csv` reports:

```text
BackingMatch = Exact
PrimarySharing = Multi-writer
SecondarySharing = Multi-writer
SecondaryDiskMode = independent_persistent
TargetNodeOccupiedByExpectedDisk = True
FinalStateCompliant = True
ReconstructionStatus = Compliant
```

## 10. Workload-owner validation

Before service restoration, perform the product-specific checks required by the clustered workload, including relevant items such as:

- Shared-device discovery and stable identifiers
- Guest multipathing or device rules
- Cluster membership and interconnect health
- Quorum, witness, reservation, lock, or fencing state
- Database or application service groups
- Data and application consistency
- Functional validation
- Approved failover or ownership transfer

## 11. Troubleshooting

### Primary preparation required

Expected when cross-vCenter migration removes Multi-writer. Use **Prepare Destination Primary** and do not change unrelated disks.

### Ambiguous mapping

Stop. Resolve with UUID, capacity, canonical path, and Primary attachment evidence.

### Target node occupied before reconstruction

Stop. Do not auto-select another unit number. Reconcile controller and private-disk topology.

### `deviceChange[n].device.key`

Use the final Phase II release. Each added device requires a unique temporary negative key.

### Final compliance failure

Keep both VMs powered off. Review final JSON, mappings CSV, operational logs, request artifacts, and task IDs before correction.

## 12. Rollback

### Before migration

- Keep both source VMs powered off.
- Reattach each original shared VMDK to the source Secondary at the original SCSI node.
- Restore disk mode and Multi-writer.
- Validate the complete source topology before power-on.

### After migration and before power-on

- Keep both destination VMs powered off.
- Preserve both evidence folders.
- Do not delete or convert VMDKs.
- Use the approved migration-platform rollback procedure.

### After power-on

- Stop client traffic and clustered services through the approved emergency procedure.
- Shut down the Secondary before the Primary unless the incident lead directs otherwise.
- Engage application, database, operating-system, storage, virtualization, and change leadership.

## 13. Controlled power-on

1. Review final evidence with all applicable owners.
2. Power on the Primary only.
3. Validate OS boot, networking, shared-device discovery, and product prerequisites.
4. Review guest and ESXi storage logs.
5. Obtain owner approval.
6. Power on the Secondary.
7. Validate the complete clustered workload.
8. Restore traffic and monitoring after technical and business approval.

## 14. Known limitations

- The toolkit does not perform migration or VM power operations.
- Guest-cluster, database, and application commands are product-specific.
- Unsupported backing types require a separate procedure.
- Ambiguous mappings require manual investigation.
- Destination storage support for Multi-writer must be confirmed.
- vSphere compliance evidence does not replace product or data-integrity validation.

## 15. Repository layout

```text
vSphere-SharedDisk-Cluster-Migration-Assistant\
├── Phase-I\
│   └── vSphere_Shared_Disk_Cluster_Migration_Assistant_Phase_I_Final_v1.2.0.ps1
├── Phase-II\
│   └── vSphere_Shared_Disk_Cluster_Migration_Assistant_Phase_II_Final_v2.2.0.ps1
├── Documentation\
│   ├── vSphere-Shared-Disk-Cluster-Migration-Assistant_Runbook_Generic_Final_v2.1.xlsx
│   └── Wiki.md
├── README.md
└── LICENSE
```
