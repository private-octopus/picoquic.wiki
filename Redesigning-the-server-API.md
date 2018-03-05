If you look at the server implementation in picoquicdemo.c, you will see a fairly simple structure:

1) Initialize the server,

2) Until the server stops, run a loop:

 * Find the next wake up time, which should be the min of the wake up time of all connections;

 * Get all the incoming packets until that time;

 * Process potential transmissions from all the connections for which the wake time is lower than the current time.

3) Release resources and memory.

The problem is with the last bullet. To list all relevant the connections, the code needs to maintain a list of connections, ordered by increasing wake time. The wake time changes when something changes the state of a connection. It could be a user interaction such as posting a message, the arrival of a message from the peer, or the sending of a message. For example, if a message is posted, the wake time will become the time to send the next message.

The "potential transmissions" list is currently provided with two APIs, "picoquic_get_first_cnx" and "picoquic_get_next_cnx". The problem found in issue #83 is that the "get_next" is defined as "get next connection with smallest wake time", and the results changes constantly as the list gets updated. So we need something to change.

My proposal is to have two APIs, one for the purpose of the server loop above, and another for simple enumeration. The enumeration need is clear: we need a list of all connections, in order for example to close them all when closing the connection. There is no need to present a particular order. The main operation that we have to worry about are creation or deletion of connections, so a double linked list will do just fine.

For the server loop, we don't need to list all connections. We just need to get "the most urgent connection", and repeat that call until the wake time of the most urgent connection is greater than the current time, or maybe just greater than the time at the beginning of the current server loop. There are two plausible approaches there. One is to snapshot the connections after all messages have been received in the current list iteration, retrieve a list of all connections with a wake time smaller than the current time, and just visit these connections. That's easy to implement, but the cost is O(N) for N connections, regardless of the number of connections visited at a given time. The other plausible approach is to maintain an ordered list, separate from the one used for iteration. We need efficient updates as connections constantly change their wake up time, and I can think of two possible solutions: a red-black tree ordered by wake up time, for which updates would be O(log N), or maybe a list of "time buckets", for which updates will be O(1) but the time precision subject to some quantization.