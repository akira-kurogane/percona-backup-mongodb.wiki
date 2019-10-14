# PBM Connection topology

`pbm-agent` nodes only connect to a single node, then auto-create connections to some other nodes in the same cluster (if a cluster). As such pbm-agents only participate in the backups and restores of a single cluster or non-sharded replicaset.

The `pbm` CLI also only works with a single cluster or non-sharded replicaset at a time. It is a stateless command though, so it can connect to different clusters from one command to the next without conflicting the operations between those clusters or non-sharded replicasets.

Definition: The **replica set with the PBM control collections** = the configsvr replica set in a cluster, or just the replicaset itself if a non-sharded replicaset.

The `pbm` CLI connects to the replica set with the PBM control collections using a replica set connection, i.e. with a "replicaSet=XXXXX" option in it. (This means it will automatically find the current primary, and automatically switch if there is election.)

The `pbm-agent` processes connects using a standalone connection, and this should only be to localhost. After that connection is established it will, using info in config sharding metadata??? and the [isMaster](https://docs.mongodb.com/manual/reference/command/isMaster/index.html) command output???, automatically make a new replicaset connection to the replicaset with the PBM control collections.

# Authentication and Authorization

The ability to connect to the mongod nodes and make reads and writes in the PBM control collections is the only form of authentication and authorization used by PBM.

The `pbm` CLI and `pbm-agent` nodes both use a mongodb user as their authentication. No specific user name is required, but it should be a user in the "admin" collection.

In theory the `pbm` CLI and every `pbm-agent` could connect with a different user, but this is not tested. There may be slight differences in the privileges that the pbm `CLI` uses vs. the `pbm-agent` processes too, but again this is not separated. They all use the same user and same role grants as of v1.0.

The roles that PBM use are: "readWrite" on every collection in the "admin" db, plus the built-in named roles "backup", "restore" and "clusterMonitor".

(A cluster or non-shared replicaset that has no authorization enabled should presumably allow the pbm-agent and pbm CLI to connect and do everything they need, but as backups are for production and this is not acceptable production practice for 99.99% of use-cases this is not tested.)

# PBM control collections

TODO: list the _admin.pbm*_ collections

TODO: explain how the command initialization, listening, status updating and logging is achieved.

# Handy external references:

* [Connection String URI Format](https://docs.mongodb.com/manual/reference/connection-string/)