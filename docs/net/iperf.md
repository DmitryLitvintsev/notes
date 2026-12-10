# Testing netork w/ iperf

## How to run one time iperf test on the nodes

```
# one-off iperf3 servers on the OSD nodes
for h in $(cat nodes.txt); do ssh -n $h 'iperf3 -s -1 -D'; done
# client -> nodes
for h in $(cat nodes.txt); do iperf3 -c $h -P 4 -t 30 -J > iperf_tx_$h.json & done; wait
jq -s 'map(.end.sum_received.bits_per_second) | add / 1e9' iperf_tx_*.json
```

For the reverse direction, start the servers again and add `-R`.


```
./deploy_ceph.sh execute "iperf3 -s -1 -D"
```