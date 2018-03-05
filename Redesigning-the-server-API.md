If you look at the server implementation in picoquicdemo.c, you will see a fairly simple structure:

1) Initialize the server,

2) Until the server stops, run a loop:

 * Find the next wake up time, which should be the min of the wake up time of all connections;

 * Get all the incoming packets until that time;

 * Process potential transmissions from all the connections for which the wake time is lower than the current time.

3) Release resources and memory.

The problem is with the last bullet. To list all relevant the connections, the code needs to maintain a list of connections, ordered by increasing wake time. The wake time changes when something changes the state of a connection. It could be a user interaction such as posting a message, the arrival of a message from the peer, or the sending of a message. For example, if a message is posted, the wake time will become the time to send the next message.

The "potential transmissions" list is currently provided with two APIs, "picoquic_get_first_cnx" and "picoquic_get_next_cnx". The problem found in issue #83 is that the "get_next" is defined as "get next connection with smallest wake time", and the results changes constantly as the list gets updated. 