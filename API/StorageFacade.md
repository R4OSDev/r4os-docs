# Console, file, directory and registry facade

The SDK wraps R4SYS with typed Zig, C and Rust views. These views validate paths,
buffers and lifecycle but do not add new kernel operations or invented file
handles.

## Console

Console output, input and STDIO use the program's console host. Kernel logging
and COM1 are not application stdout fallbacks.

## Files and directories

File operations are path-based where the R4SYS contract is path-based.
Directory enumeration uses bounded caller buffers and explicit end/error
states. Atomic replace/update helpers bind staging, target, backup and
identity checks so applications do not reimplement system-file transactions.

### Actual path name limits (0.88.27)

`R4SYS.file_name_limits(path, out)` returns a 56-byte `FileNameLimits`
snapshot for the actual resolved mount. SDK syntax acceptance does not
establish provider acceptance. In particular, `C:\BOOT\...` resolves to the
boot FAT32 provider even when the visible C: drive uses NTFS. Neither the
final file nor its parent directory must exist for this query.

Public wrappers are Zig `Files.nameLimits` / `Context.fileNameLimits`,
C `r4_files_name_limits` / `r4sys_file_name_limits`, and Rust
`Files::name_limits`. The query does not enumerate files, scan free space,
reserve a name, or retain a mount. `mount_slot` and `mount_generation` identify
the snapshot only when `MOUNT_IDENTITY` is set. Unsupported providers or an
unavailable callback return `UNSUPPORTED (-2)` and preserve caller output;
zero fields without `KNOWN` do not establish a zero-length limit.

The current FAT32 and NTFS providers support 255 UTF-16 code units per
component, with an effective ceiling of 765 UTF-8 bytes. A supplementary
Unicode scalar consumes two UTF-16 units. The raw and resolved visible path
must fit 1023 UTF-8 bytes, including its drive prefix when resolved and
excluding NUL. Relative names must also fit after CWD resolution. These
provider/kernel budgets are separate from the SDK path parser's current
260-character syntax budget and its C/Rust non-BMP syntax restriction.

`name_rules` describes actual provider behavior. FAT long names exclude
leading/trailing dots, all-space names, controls below U+0020, U+007F,
U+FFFF and `\/:*?"<>|`. These long-name restrictions apply after the
existing short-name predicate: for example, `A.` remains an accepted short
alias. FAT's APPEND-new-file path additionally requires a short name; ordinary
write and stream CREATE support valid long names. NTFS uses its existing
volume UpCase collation; FAT retains its existing ASCII case folding.
Neither implies Unicode normalization.

`atomic_rules` is independent of ordinary CREATE. Both current providers
require short stage and backup basenames; owned create-only publication also
requires a short FAT target. A short basename consists of 1..8 ASCII letters,
digits or `_-$~`, with one optional dot and 0..3 extension bytes from the same
repertoire. Ordinary atomic replacement can target a supported long name.
Same-directory, same-volume, alias and ownership rules still apply.

Stream begin and atomic replacement distinguish `NAME_NOT_SUPPORTED (-64)`
from `NAME_TOO_LONG (-65)`, general `INVALID`, and I/O failures. These two
preflight failures preserve existing files and allocate no new stream.
Malformed Unicode remains invalid syntax. Other operations retain their own
status domains. Rust failed stream opens need no abort for these two precise
name failures; other ambiguous failures retain their cleanup obligation.

The document-save helper already uses `DS` plus six hexadecimal digits and
`.TMP`/`.BAK`, checks collated aliases and tries up to 64 candidates. It keeps
the full target name and performs no truncation or direct-write fallback.
Consumers choosing their own stage names can query the actual target mount
and must still handle a rejected operation or collision.

The original external Exchange report has no exact provider, name or release
identity. Its `INVALID (-1)` was not reproduced on Kernel419/SDK108:
43- and 255-byte ASCII CREATE/readback worked on actual private-image FAT32
and NTFS volumes. The confirmed gaps were generic FAT name errors and the
separate atomic staging restriction. This does not establish a general R4OS
8.3 requirement.

## Streams

A stream has begin, ordered writes, finish and abort. Offsets and final size
are checked; a failed abort or finish remains visible. Caller buffers are not
retained after a synchronous write.

## Registry and R4STD config

The registry facade reads and writes typed R4R1 values through R4SYS. R4STD
provides separate library-local settings, date/time and R4S configuration
tables. There is no R4STD platform group or second registry implementation.

`Registry.beginSnapshot` returns a caller-owned cursor for child-key or value
pages. `RegistrySnapshot.page` writes only to caller-provided entry and data
buffers and exposes complete, more and restart explicitly; consumers discard
an attempt after restart. The facade checks the optional slots before use, so
applications can retain legacy per-entry enumeration as a compatibility
fallback.

`RegistryBatchBuilder` writes fixed-layout operations and every referenced
path, name and payload into caller-provided storage. `Registry.applyBatch`
returns both the raw Registry result and `RegistryBatchResult`, including the
before/after generation, failed index and atomic commit status. The Zig and C
facades neither allocate nor retain those buffers. Individual typed Set/Delete methods remain separate explicit operations;
they do not emulate a missing atomic batch operation.

Implementations are in `Repositories/Core/SDK/r4os/app_storage.zig`, the matching
C headers under `Repositories/Core/SDK/Shared/C/` and the independent R4STD unit
under `Repositories/Libraries/R4STD/`.

## Physical devices and exclusive maintenance

`r4os.storage.Context` and the C `r4os/storage.h` facade expose the additive
R4SYS storage contract. Inventory returns a generation and bounded slot counts;
consume every slot, including unmounted/unknown/failed partitions, and restart
on STALE. Device references bind a registration generation; targets also bind
the table generation, complete region and partition GUID. Volume references
bind an exact mount incarnation. Never retain only a drive letter as a raw
maintenance target. Partial tables, unsupported geometry and exhausted
capacity reject destructive admission.

`claimBegin` accepts a whole device or one complete partition. It rejects
open uses before changes, closes affected admission, flushes and invalidates
cached sectors, drains and detaches affected mounts. Read/write/flush using
the returned claim are bound to the exact logical program thread. Raw buffers
are caller-owned and limited to 256 sectors of 512 bytes per call. A failed
write can have changed a prefix; the caller must treat the target as uncertain.

`claimEnd` closes raw admission, flushes, rescans and remounts matching prior
identities unless KEEP_UNMOUNTED is requested. BUSY retains the claim for
retry. Successful close and terminal I/O/remount failures consume it; both
facades clear the caller's token in those cases. A failed target stays in the
inventory with its error. Program/thread retirement drains outstanding I/O
and releases abandoned claims through the cleanup worker. Runtime-required
volumes remain protected.

File operations stay path-based. Each kernel call pins the actual backing
mount before entering the filesystem queue, including the internal BOOT
alias. Existing write-stream handles retain their mount across calls.
`useBegin(path)`/`useEnd` retain a real volume use for multi-call activities,
without inventing file handles. SSH/SFTP/SCP and FTP hold these uses for their
actual file/directory/transfer lifetime. New services use their older behavior
only if the provider has neither volume uses nor exclusive storage claims;
a partially available new contract fails closed.

Explicit mount/unmount, rescan and letter assignment use the same admission
mechanism. Unrelated volumes and Recovery's RAM runtime remain usable during
a partition claim. Re-enumerate after completion: old mount and table
references must not become valid again.

Recovery can reserve `R:` during its verified initial boot for the exact
physical source-device incarnation while `C:` is RAM. After replacing that
same device, explicit mounting of its new FAT32 Recovery partition may reuse
`R:`. The reservation never follows a copied GPT ID or a new device occupying
the old slot. Normal R4OS boot does not establish it. The installer selects
and checks the new partition; the kernel only enforces the device-bound
reservation. An untouched failed claim closes with ordinary remount; after
the first write attempt, the installer requests KEEP_UNMOUNTED and publishes
only freshly verified volumes.

## Shared partition and formatting tools

`r4os.storage_tools` owns userland/host GPT/MBR editing and FAT32/NTFS
formatting. `storage_tools_guest.Target` adapts a complete physical target
and its live claim; `storage_tools.host_file.File` uses a locked positional
host file. They share sector-relative I/O and a 128-KB transfer limit.

Prepare every layout, metadata buffer and source before starting execution.
The partition plan captures the actual parsed table bytes and rechecks their
SHA-256 after exclusive admission. Unknown, hybrid, extended or inconsistent
tables reject ordinary editing; explicit CLEAN and subsequent creation are
separate destructive operations. New partition starts align to 1 MB.

A formatter receives a complete target region and bounded caller-owned work
buffer. Quick writes filesystem administration, Full also zeros free space.
NTFS streams the cluster bitmap instead of allocating a volume-sized image;
its metadata source and byte receipts are SDK-owned. Existing whole-image
fixture builders retain an explicit RAM compatibility call.

Progress distinguishes the first failure and LBA, attempted writes, fully
acknowledged sectors, flush and verification. A failed backend call may have
changed an unknown prefix; no automatic write retry or power-fail atomicity
is implied. Backup/main ordering and metadata readback are followed by the
normal checked claim close, rescan and fresh mount identities. See the SDK
owner documentation for limits and the grouped component fixture.

Partition identity changes (0.76.10)
------------------------------------
Claim completion restores only surviving disk GUID/MBR ID, partition number,
bounds, unique GUID and type. Deleted or reidentified partitions do not inherit
old letters or installation roles and are not remount failures. A matching
identity with a damaged filesystem still reports a real remount failure.
R4PART OFFLINE flushes/detaches affected mounts with KEEP_UNMOUNTED; this
survives application EXIT. ONLINE explicitly mounts them again and does not
change device power or prevent another explicit mount.

Offline NTFS growth (0.76.11)
---------------------------
R4PART EXTEND uses SDK storage_tools.ntfs_extend with an exclusive whole-disk
claim for the table change. The partition starts and IDs stay fixed. The
prepared metadata plan relocates the cluster bitmap into adjacent new space,
updates MFT/root duplicated sizes and $Bad, then publishes both boot sectors.
Dirty marking, table/bitmap/metadata/boot publication and final clean marking
have explicit flush/readback barriers. The plan and working buffer are bounded;
bitmap size does not become a volume-sized RAM allocation. Fingerprints are
rechecked after unmount and before writes. No automatic power-fail rollback.
Unsupported/dirty layouts and busy volumes reject before mutation; interruption
can require external NTFS/table repair. SDK/DOCUMENTATION.de.txt specifies the
accepted geometry and actual persistence windows. On success R4PART restores
only the resized target at its former letter after a fresh identity check.
The kernel's generic identity/size restoration rule remains unchanged.

Offline NTFS shrink (0.76.12)
---------------------------
SDK storage_tools.ntfs_resize owns both directions (ntfs_extend is a compatible
alias). SHRINK QUERYMAX scans the actual bitmap and active MFT attribute runs;
fixed file/metadata clusters, real replacement-bitmap space and a 16-MB floor
set the executable maximum. The bitmap may move; file data and other metadata
stay at their LCNs. A bounded bitmap cache validates run allocation and rejects
references shared with the retired bitmap. The MFT and the bitmap used for the
query are fingerprinted and rechecked before writes, for either resize direction.
The accepted profile has no attribute-list/extension records and at most one
million MFT records; metadata runs retain their tighter bound. This is not a
complete filesystem repair or defragmenter. The SDK owner contract lists limits.
SHRINK DESIRED=MB removes exactly the requested amount, or without DESIRED the
current maximum. The smaller filesystem and both boot copies become durable
before the smaller GPT/MBR boundary; clean marking and remount require both to
succeed. Failure leaves the affected target unmounted with its actual progress.

GPT inspection/repair and R4PART scripts (0.76.13)
------------------------------------------------
SDK storage_tools.gpt_repair.Report independently checks both GPT headers and
arrays, CRCs, geometry, partition identities and overlaps. R4PART CHECK GPT
requires matching intact copies. REPAIR GPT restores only a damaged counterpart
from a unique intact copy; conflicting/invalid sources or I/O ambiguity refuse.
Under the whole-disk claim it revalidates the full observed SHA-256 fingerprint,
then writes/flushes/verifies the bad array before its header. The good copy,
protective MBR and partition payload remain untouched. Accepted geometry and
counterpart placement are documented in SDK/DOCUMENTATION.de.txt.
R4PART /S preloads at most 64 KB UTF-8, with 512-byte lines and optional BOM.
It uses the same commands and explicit confirmation lines; first error/EOF at
a required confirmation stops with code 1, success/EXIT returns 0. It retains
no script file handle during mutation. Failed SELECT clears prior selection.

## Copying with bounded storage

`Files.copy` and C `r4_files_copy` use the optional R4SYS
`file_copy_buffered` operation. One paired filesystem request keeps the
source identity stable through every read and destination append. The
caller owns the nonempty scratch buffer until return; old providers report
unavailable. Exact completed bytes, source size, chunk count and largest
chunk remain available on failure. Success includes final flush; failed
copy cleanup can itself fail, so progress is not a durable retry offset.
Same-file aliases are rejected before any destination preparation.


## Resumable directory generations (0.81.26)

`Files.iterate` and `r4_files_iterate` use optional R4SYS `directory_next`.
The caller owns the 1088-byte cursor; discarding it cancels without a close
operation. Each call validates the logical caller, mount generation,
directory identity and mutation history under the filesystem request gate.
The backend retains physical FAT position/LFN state or a bounded NTFS I30
stack. A call examines at most 256 physical entries before returning progress;
the facade resumes after a cooperative yield. A found entry also carries its
FileInfo metadata, avoiding a separate name lookup for every row.

EOF is explicit. Restart (-10), I/O and output-capacity errors are failures,
never a successful partial listing. On restart discard all accumulated rows
and create a new iterator. A directory-change cursor must also bracket work
performed after enumeration when a consumer publishes a complete generation.
Older tables retain legacy index enumeration. Explicit index positioning and
`revisitAfterRemoval` preserve their old live-index semantics.

Explorer retains one complete sorted generation and uses binary page
selection. A changed directory, navigation, refresh or sort configuration
builds a private candidate before replacing the visible rows. Each generation
is limited to 16 MB; old and candidate storage, including allocation growth,
can overlap. Capacity exhaustion/OOM does not truncate results and retains the
previous view. Shortcuts keep their existing title/icon resolution policy.

A2-0013: R4SYS v25 haengt directory_next an Slot 155 an, alte Slots/Signaturen bleiben unveraendert. 1088-Byte-Cursor im Aufrufer bindet logischen Thread/Generation, Mount, Verzeichnis und Aenderungssequenz; keine permanente Kernelallokation oder Closepflicht. Maximal 256 physische Eintraege pro Aufruf, Fortschrittsrueckgabe statt langem Gatebesitz; FAT haelt Cluster/Slot/LFN, NTFS einen I30-Stack von maximal acht Ebenen. Mutationen, History-Overflow, Owner-/Mount-/Pfadwechsel verlangen expliziten Neustart und Verwerfen der Teilgeneration; Fehler liefern kein EOF. Namen und FileInfo kommen gemeinsam aus demselben Eintrag. Zig- und C-Iteratoren verwenden den optionalen Tail mit altem ABI-Fallback; explizite Delete-Iteration behaelt nach revisitAfterRemoval die bisherige Live-Indexsemantik. Explorer 0.1.19 baut eine vollstaendige sortierte Kandidatensicht auf (maximal 16 MB je Generation), publiziert erst nach EOF/Aenderungspruefung und nutzt danach binaere Seitensuche ohne erneute Enumeration. OOM/Lese-/Mutationsfehler behalten die letzte vollstaendige Sicht. Vorherige und neue Generation koennen waehrend des Aufbaus nebeneinander leben; 16 MB ist keine Zusage fuer Gesamt-/Spitzenspeicher. Kein stiller Erfolgsbeschnitt. Kernel 0.1.229; Recovery/Kernel 0.1.61, Menu 0.1.23 mit kompatibler Owneruebernahme, eingefrorenem Scheduler und unveraenderten 39 importierten Runtime-Modulen. Recovery nimmt erforderliche FAT-LFN-/Wachstumsregeln und VFS-Aenderungsbenachrichtigungen mit; fehlende optionale R4SYS-Tails bleiben Null. Kontrollierte Contract-Baselines nach Signatur-/Slotpraefixvergleich neu erzeugt; keine andere Plattformgruppe erweitert.

Nachweise: bestehender NTFS-Tree-Hostlauf PASS (1700 Dateien/1905 physische Cursorbesuche statt mindestens 1445850 Namen bei wiederholter Praefixauswahl; lange Namen, mehrstufige Indizes, halbe/vollstaendige Loeschung, 2000 Mutationen und 5x40 Crashbudgets). Aktuelle FAT-Cursor-/LFN-Funktionskoerper mit RAMsektoren: 2000 Dateien/2001 Slotbesuche und 126 Cluster, 255 UTF16-Einheiten ueber Cluster-/256er-Grenzen, EOF, IO, ungueltige FAT-Linien, Zyklen und LFN-Pruefsummen PASS (3 Faelle). Aktueller R4SYS-Funktionskoerper mit Gate-/Mountmocks: Fehler lassen Cursor/Output unveraendert, Restart nach Owner/Mount/Knoten/Mutation/Overflow, Fortschritt/EOF und kein verbliebener Mountpin PASS. Bestehende Zig-Storagefacade 4/4 und C-Facade mit neuem/kleinem Table, Restart/Metadaten/EOF/Removal PASS. Aktuelle Explorer-Seitenfunktion mit injiziertem Allokator und R4SYS-Mocks: 130 Eintraege einmal (131 Aufrufe), mehrere Seiten ohne weitere Enumeration/Metadatareads, IO/Mutation/OOM erhalten vorherige Ansicht PASS. Vorhandene Storagebesitzertests 18/18, Contract-Generator 26/26 Mutationen plus Zig/C-Layouts PASS. Normale Kernel-/Explorer- und Recovery-Builds PASS. Kein neuer Dauer-Gate, kein Hardware-/QEMU-Test, keine Laufzeit-/FPS-Zusage. Belege Temp/Astra2/Implementation/*-26-*.log. Astra2.json historisch unveraendert.

Capture stage admission (0.86.85)
--------------------------------
The current provider distinguishes ordinary `file_stream_open_create` from
`create | lease`: ordinary CREATE atomically refuses an existing file;
lease-open may replace an existing unclaimed private stage. The latter
requires a namespace the caller is already entitled to replace. The Zig
`Files.ownedCreateWriter` uses lease-open and does not by itself protect a
foreign pre-existing stage. Capture instead opens with CREATE alone, keeps
its path in the existing SDK `OwnedStageWriter`, then calls
`finishKeepOwnership` and create-only/owned-stage atomic publication.
Current atomic publication requires short 8.3 stage and backup names in the
same directory; a long final target is supported on NTFS. Only a real
publication or abort receipt releases ownership. A failed abort keeps the
exact owner; a missing stream is not a file-deletion receipt.

Fortschreibung 0.90.66 - App2-Dateiverbraucher
--------------------------------------------
Explorer34 liest FileMetadata2 und ganze DirectoryMetadata2-Seiten ueber
die normale Generation2-Fassade. Ein DirectoryMetadataCursor2 gehoert
dem erzeugenden Task. Nach dem Workerjoin prueft Main kopierte Namespace-,
Mount- und Aenderungsfakten und erzeugt seinen eigenen begrenzten Cursor.
Ein neuer Detailworker prueft portable Metadaten und DirectoryChangeCursor.
Die vollstaendige Kandidatensicht bleibt bis zur geprueften Adoption privat.
Shortcutbilder pruefen ihre ganze Dateiidentitaet und ihren echten Parentmount.

Kopieren nutzt Files.copy und dessen bestehende Providertransaktion mit
einem synchron gehaltenen16KB-Arbeitspuffer. Ein geschriebener Fehlerpraefix
wird sichtbar gemeldet. Die bestehende FAT-Mutationsgrenze gilt weiter.
R4Part9 bindet die512Byte-Formattergeometrie und ganze Geraete-/Layout-
generationen mit BlockTransferShape. Der KVM4-Nachweis prueft ausschliesslich
die eigene256MB-Testplatte mit unabhaengigen GPT-/NTFS-/FAT32-Orakeln.
Quellen, normales Artefaktreadback, Remount und Fehlergrenzen stehen in
API/ConsumerMigration.txt und Research/API-ABI/Migration/0.90.66.
