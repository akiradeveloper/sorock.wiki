# The principle in membership change: single-server changes

There are two ways to change the cluster membership in Raft: one is by joint concensus and the another is single-server changes.

In the initial Raft paper in journal, joint consensus was used to change the membership but later the author found the fault in joint consensus algorithm, and the lastest dissertation paper uses single-server changes. lol use this.

So what is single-server changes? As its name, this algorithm add or remove only one server at a time.

These operations are represented as special command and replicated in the cluster as well as normal commands.

In lol, these special command acks when it is committed so the majority knows the latest membership and the next leader will be chosen from these servers.

Plus, single-server changes always overlap at least one node between before and after. (following figure from Raft paper describes when adding one node.)

![](images/single-server-changes.png)

So the next leader always know the lastest membership and never go back.