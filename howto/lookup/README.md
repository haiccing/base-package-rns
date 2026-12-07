# lookup

Asks a peer of a swarm who is in the swarm, who is active and where a peer lives.

A swarm is there with its master and two peers (the swarm package's
how-to `swarm`). Any peer answers from its own replica of the lookup
db; the master is asked only to change it. The steps beside this page,
`steps.haicc`, are the same commands with what each answers.

## Steps

```sh
# who is registered and active, asked of a peer
haicc host/swarms/swarm-1/peer-1 rns/status
# the same, asked of the master: the lookup db itself
haicc host/swarms/swarm-1/master rns/status
# where a peer lives: its machine, its folder there, its key
haicc host/swarms/swarm-1/peer-1 rns/resolve . swarm-1/peer-2
# a peer stopped renews no lease: quiet once its lease ran out
haicc host/swarms/swarm-1/peer-2 service/stop
haicc host/swarms/swarm-1/peer-1 rns/status
# started again: active again
haicc host/swarms/swarm-1/peer-2 service/start
```

## Notes

- **As of its last turn**: a peer's answer is its replica's, brought up
  to date each time it renews its lease, a third of the lease apart;
  `synced` says when.
- **Quiet takes a lease**: 15 seconds unless the swarm was made with
  another (`swarm/create <position> <seconds>`).
