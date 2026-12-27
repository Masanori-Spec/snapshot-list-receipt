# SnapshotListReceipt

[配布ZIPをダウンロード](./SnapshotListReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Offline, bounded sequential compatibility receipt for Java CopyOnWriteArrayList snapshot iterators and subList lifecycle. An iterator retains slots from its creation, even if a later root change replaces the list's current slots. Equal payloads can hide different references; a mutable payload may still change inside an old snapshot. The current subList can become invalid in the tested JVM while an iterator captured from it continues reading its original snapshot.

The Java API provides the actual list/iterator. This tool compares explicit sequential old/candidate operation traces, checks public observations against two bounded models, and finds the minimum permitted edits preserving chosen evidence. Distinct from ListFactoryReceipt (factory/backing array/wrapper propagation), IteratorCursorReceipt (mutable ArrayList/LinkedList iterator), and ListRotationReceipt (nonstructural permutations). No concurrent execution, real thread/lock control, thread-safety, memory ordering, performance or general safety claims. Fixed synthetic local data only; no real records, external files, accounts, network, arbitrary source, custom callback or arbitrary collection.

## Run

Python 3 standard library and trusted OpenJDK **21.0.13.1** source-file launcher (verified Linux/Python 3.12.16). No packages required, JDK not bundled. Untested runtime, unexpected native discrepancy, or incomplete permitted-choice proof HOLD.

    python3 -B snapshot_list.py plan examples/01-same-reference-versus-equal-other.json --out receipt.json --export replay
    python3 -B snapshot_list.py check examples/01-same-reference-versus-equal-other.json receipt.json
    python3 -B replay/replay.py replay/recipe.json --out-dir rerun

Exit 0 certified/checked, 3 HOLD, 2 invalid input or I/O. Fresh output paths. Export includes standalone replay.py and SnapshotListProbe.java, recipe, trace, observations, .final/.evidence.json. The .final bytes are canonical ASCII JSON of raw core observation plus LF; no serialized Java objects. Check recomputes full receipt. Expected API exceptions can be observed/certified; the harness catches them and continues, not a guarantee about uncaught application exceptions.

## Contract v1

1..12 steps; old and 1..5 distinct permitted choices per step (choice 0 candidate); 1..4 named fixtures. Fixture root contains <=8 references as null or ID 0..3; cells contains four synthetic mutable integer payloads -2..2. Separate cell IDs can have equal payload; synthetic Cell.equals compares payload only, actual null is Java null. IDs encode distinct reference objects; repeated IDs refer to same object. No other data. Fixture begin,end half-open range, valid in root, gap bounded in initial source (root/view). Initial root is a real CopyOnWriteArrayList, one initial backed subList, one initial ListIterator of source. Restart recreates them and restores original cell payloads.

Each policy exactly op,i,j,id (fixed identifier, i -1..20, j -2..20, id null or 0..3). new_view uses i,j half-open endpoints, possibly invalid bounded endpoints. root_get/set/insert/remove, view_get/set/insert/remove and capture_root/capture_view use i as index; set/insert use id as value. root_remove_value/view_remove_value and root_add_absent use id, actual object equality. iter_set/iter_add use id; iter_remove has no args. cell_set uses i=0..3, j=-2..2, id=null. next/previous, root_clear/view_clear, root_add_empty/view_add_empty (actual addAll of empty list), restart/noop are fixed calls. Unused i,j zero, unused id null; insert adds before index, remove integer index versus remove_value object are distinct. Invalid initial fixture counts/ranges rejected. No arbitrary input Java code, collection or predicate.

## Observations and scope

- Actual iterator is a snapshot of original slots; reads continue even after root insert/remove/set. The mutable cell payload is shared by reference (not deep copied), so snapshot_values can change with unchanged snapshot_ids. At capture, a second separately created actual iterator drains the same source without mutating primary. Its returned cell references are retained for later observation; primary next/previous returns and gap/hasNext/hasPrevious are checked against them. This is public snapshot evidence, not internal array inspection or reflection.
- Iterator set/add/remove are unsupported even before traversal; expected UnsupportedOperationException. EOF next/previous NoSuchElementException retains cursor. Null cell result has kind=cell with value null, distinct from void/exception. Result payload captured at the moment of call.
- Backed subList own successful mutation reflects in root and remains valid. The Java API leaves externally modified backing-list view semantics undefined. In tested version, successful root insertion/removal/different-reference set/clear expire current subList. Same-reference set, empty addAll, failed missing removal/addIfAbsent and cell payload changes can retain view; root clear of an empty list can still expire it. Equal-but-distinct cell references may expire view without displayed payload difference. This is pinned-runtime diagnostic, not a general fail-fast, concurrent or safety guarantee. Actual view.size and toArray probes detect ConcurrentModificationException while old view iterator still reads; view_get/set/remove invalid index can take priority over expired-view error, but view_insert/capture_view checks expiry first on tested build. Row retains exact exception class. Invalid root get/set/remove use observed ArrayIndexOutOfBoundsException, other index failures may use IndexOutOfBoundsException.
- New_view rebinds harness's view handle, not old captured iterator. view_serial and snapshot_view_serial are harness bookkeeping (not native private generation counters). Source identity can diverge even if content matches; comparison to an expired/replaced view is unavailable (snapshot_source_now null), source_diverged true. The previous snapshot stays readable. Valid source current IDs compared exactly, payload-only equality with distinct IDs flagged separately.
- Raw observations root_ids/root_values, view_ids/view_values/view_size or view_error, view_serial, snapshot_ids/snapshot_values/source/source serial, next/previous index, has_next/has_previous, cells, result. Derived metrics view_valid/view_expired, root_length/snapshot_length, snapshot_left/right, next_cell/previous_cell (present,id,value), snapshot_source_now/source_diverged/view_replaced_since_capture/stale_view_iterator, root_slots_changed/root_values_changed/snapshot_slots_changed/snapshot_values_changed, view_expired_now/view_revived_now, cursor_delta, retained_after_error, same_payload_different_ids, cell_result_present/cell_result_null, status/ready/state/size/output_hex/diagnostic.
- Views id,fixture,stage (0 initial),metric,target old/candidate hard equality or soft secondary objective; 1..60 with at least one hard. Minimize changed candidate sites, then all changed selected views including soft, then lexicographic choice indices. Complete full first feasible depth, max 10,000 vectors; any encountered native/model disagreement or incomplete proof HOLD. Scope only fixed sequential synthetic calls. JSON <=6 MB.

## Verify

    python3 -B tests/oracle.py
    for i in 0 1 2 3; do python3 -B tests/matrix.py --shard "$i" > "matrix-$i.json"; done
    python3 -B tests/matrix_merge.py .
    python3 -B tests/release.py
    sha256sum -c SHA256SUMS

Production models explicit slot/view validity and cursor. Independent oracle uses immutable tuples, a separately modeled array-generation relation, and left/right iterator zipper. Exhausts every allowed vector for bounded oracle contracts, checks native actual list/view/iterator observations and isolated capture evidence. No thread or lock methods are invoked. See VALIDATION.md and verification JSON.

Primary source: [Java SE21 CopyOnWriteArrayList](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CopyOnWriteArrayList.html). MIT including inherited notices.
