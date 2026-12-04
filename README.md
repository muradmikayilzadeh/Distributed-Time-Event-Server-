# Distributed Time Event Server

A multithreaded timer server in C. Client programs send it requests over the network, like "notify me at this exact time" or "notify me every 500 ms, 10 times". The server keeps track of all of them and fires each event when its time comes. Clients can also cancel an event they don't need anymore.

I built it for my Operating Systems class (CIS 415) at the University of Oregon.

## How it works

The server runs two threads.

The first thread listens for requests from clients. It understands three kinds:

```
OneShot|<clid>|<secs>|<usecs>|<host>|<service>|<port>
Repeat|<clid>|<msecs>|<repeats>|<host>|<service>|<port>
Cancel|<svid>
```

Each new event gets a server ID, which is sent back to the client so it can cancel the event later. Requests that aren't valid get a failure response.

The second thread is the timer. It wakes up every 10 ms, checks the current time and fires every event that's due. Events are kept in a priority queue sorted by when they should fire, so the timer only has to look at the front of the queue. Repeating events are put back into the queue with their next fire time until they run out of repeats.

You can't remove an item from the middle of a priority queue, so cancelling works a little differently. Every event is also stored in a hash map by its server ID. A cancel request looks the event up there and marks it as cancelled. When the timer gets to that event, it throws it away and frees its memory instead of firing it.

## Versions

The project was built in stages. Each version is in its own file:

| File | What it does |
|---|---|
| `dtsv1.c` | Sets up the network service and echoes back whatever request it gets |
| `dtsv2.c` | Parses each request and rejects any that are invalid |
| `dtsv3.c` | The full server, with scheduling, repeating events, cancelling and the timer thread |

## Building

```bash
make dtsv1 dtsv2 dtsv3
./dtsv3
```

The server listens on port 19999. It depends on two libraries that came with the course: BXP (for the network messaging) and ADTs (for the priority queue, hash map and queue). They have to be installed in `/usr/local` for it to build. The client programs from the course aren't included in this repo.

`Distributed Time Server.pdf` is the original assignment spec.
