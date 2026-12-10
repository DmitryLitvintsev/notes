# Ceph: OSDs, hosts and disks of a pool

Run on the admin node (needs the keyring) with `jq` installed. Set `POOL` first.
For an RBD image, use its data pool (`data_pool` in `rbd info <pool>/<image>`
if it's erasure-coded, otherwise the image's own pool).

```
POOL=cephfs.myfs.storernd
```

## 1. OSDs holding the pool's data

Taken from the pool's placement groups, i.e. where the data actually is:

```
ceph pg ls-by-pool $POOL -f json \
  | jq -c '[(.pg_stats? // .)[].acting[]] | map(select(. != 2147483647)) | unique' > /tmp/pool_osds.json
jq length /tmp/pool_osds.json          # number of OSDs
```

- `(.pg_stats? // .)` handles both output formats: newer releases wrap the list
  in `pg_stats`, older ones return a bare list.
- `2147483647` marks an empty slot in an erasure-coded placement group, not a
  real OSD.
- This overwrites `/tmp/pool_osds.json`. To keep several pools side by side,
  use one file name per pool.

## 2. Disk behind each of those OSDs

Columns: OSD id, host, device, rotational (`1` = HDD), size, drive model/serial.

```
ceph osd metadata -f json \
  | jq -r --slurpfile ids /tmp/pool_osds.json '
      .[] | select(.id as $i | $ids[0] | index($i))
      | [.id, .hostname, .devices, .bluestore_bdev_rotational,
         ((.bluestore_bdev_size | tonumber) / 1e12 | floor | tostring) + " TB",
         .device_ids]
      | @tsv' \
  | sort -n | column -t
```

Summaries from the same output, by adding a pipe at the end:

- OSDs per host: `| awk '{print $2}' | sort | uniq -c`
- HDD vs flash: `| awk '{print $4}' | sort | uniq -c`

## 3. Hosts holding the pool, with the pool's OSD count per host

```
ceph osd metadata -f json | jq -r --slurpfile ids /tmp/pool_osds.json \
  '.[] | select(.id as $i | $ids[0] | index($i)) | .hostname' | sort | uniq -c
```

## Other views

All OSD hosts, with their OSD ids:

```
ceph node ls osd
ceph node ls osd | jq -r 'keys[]'                                   # hostnames only
ceph node ls osd | jq -r 'to_entries[] | "\(.key)  \(.value | length)"' | sort   # OSDs per host
```

What the pool is *allowed* to use, per its CRUSH rule (step 1 shows where the
data actually is):

```
RULE=$(ceph osd pool get $POOL crush_rule -f json | jq -r .crush_rule)
ceph osd crush rule dump $RULE       # the "take" step names the root and device class, e.g. "default~hdd"
ceph osd tree --show-shadow          # then find that root/class in the tree
```

Erasure-code profile (k, m):

```
ceph osd erasure-code-profile get $(ceph osd pool get $POOL erasure_code_profile -f json | jq -r .erasure_code_profile)
```

Placement groups each OSD is primary for, to check the primaries are spread
evenly:

```
ceph pg ls-by-pool $POOL -f json | jq -r '(.pg_stats? // .)[].acting_primary' | sort -n | uniq -c | sort -rn | head
```

Host of an OSD:

```
ceph osd find <id> | jq -r .host
```
