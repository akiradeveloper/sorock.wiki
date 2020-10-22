# Initialize the cluster

As explained, in lol adding and removing a server to and from the cluster is just an extension of normal log replication. This means the cluster must have a leader to accept spacial requests: `AddServer` and `RemoveServer` which leads to append a special command called `ClusterConfiguration`.

When you start a single Raft server, you may think the node automatically form a small cluster with one node and become a leader but this is a wrong assumption because starting a second server will cause *split brain* where there are two leaders at the same time. This is what Raft's election algorithm tries to avoid by choosing only one leader in a single term.

You now learned that starting a server does not automatically form a cluster nor give it a leadership. However, this leads to an other problem: How to add servers? Since there is no leader to accept `AddServer` request.

To form the initial cluster, you must call special `InitCluster` RPC to a server. This results in forming the initial cluster and make the server leader after the initial election. Once `InitCluster` is completed, `AddServer` or `RemoveServer` will be accepted by the cluster and you can change the cluster membership.

![](images/init-cluster.png)