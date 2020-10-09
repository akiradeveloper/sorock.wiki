# How to interact with the cluster

In Raft, command is sent to the leader and the command is processed by the state machine. That is the textbook description.

However, this needs to sending the request to the leader (lol implements forwarding so user request sent to any of the servers are forwared to the leader), the command is replicated by the majority of servers, wait for application to state machine and finally respond. This takes much time.

Some command may need all these processes before response but other may not. For example, some command may be allowed to ack before application as it is guaranteed to be applied in some time later.

lol allows clients to interact with the cluster or particular node in various ways. Here is the list:

## request_apply

The command is sent to leader, appended to log, replicated to majority, applied and then ack.

## request_commit

The command is sent to leader, appended to log, replicated to majority and then ack.

## process_by_leader

The command is sent to leader, processed and then ack.

## process_locally

The command is sent to the designated server, processed and then ack.