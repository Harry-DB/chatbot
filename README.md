# Multithreaded Chat Application

Harry Draper-Barr CID: 02441168

Shreyash Singh CID: 02582468

---

## Table of Contents

1. Brief Top Level Summary
2. Compiling and Running
3. Features Implementation
 - Client
 - Server
 - Synchronisation
 - History at Connection
 - Remove Inactive Clients
4. Extensions
 - Chat Rooms
 - User Interface
 - Extra Features
5. Testing
6. Design Decisions and Known Limitations
7. Summary Table
8. Use of AI Tools
9. References

---

## Brief Top Level Summary

This project implements a multithreaded, multi-client chat application in C, using UDP sockets for communication between one server and many clients. It demonstrates the main concepts from the module:

- **Concurrency:** the server handles every request in its own thread, and each client runs separate sender and listener threads.
- **Synchronization:** a reader-writer lock built from semaphores protects the client list and the min-heap, a mutex protects the chat history, and a mutex protects the client's screen.
- **Network communication:** UDP socket programming.

## Compiling and Running

The client's interface uses the ncurses library. Install it once:

```
sudo apt install libncurses-dev
```

Compile:

```
gcc -Wall -pthread chat_server.c -o chat_server
gcc -Wall -pthread chat_client.c -o chat_client -lncurses
```

Run the server in one terminal (or in the background with `./chat_server &`):

```
./chat_server
```

Run each client in its own terminal, and the admin client with the `admin` argument:

```
./chat_client
./chat_client admin
```

Only one admin client can run at a time, because only one program can use port 6666.

## Features Implementation

### Client

UDP communication between one server and multiple clients.

- The server binds to UDP port **12000** (`SERVER_PORT` in `udp.h`).
- Each normal client binds to port **0**, so the operating system gives it any free port. This means several clients can run on the same machine.
- The admin client binds to port **6666**.
- All communication uses the course functions `udp_socket_open`, `set_socket_addr`, `udp_socket_read` and `udp_socket_write`.
- The server identifies each client by its IP address and port, taken from `udp_socket_read`.
- Every message has the form `type$ content`. The text before the first `$` is the request type.

### Client Requirements

Each client runs two threads:

| Thread | Description |
|---|---|
| Sender | Reads the user's keys, builds the current line, and sends it to the server when Enter is pressed |
| Listener | Waits for messages from the server, splits them at the first `$`, and acts on the type |

How the listener acts on each message type:

| Type received | Client action |
|---|---|
| `ping$` | Automatically replies `ret-ping$` (not shown on screen) |
| `err$` | Shows `Error: ...` |
| `history$` | Shows the message labelled `(earlier)` |
| `disconn$` / `kick$` | Closes the screen, prints the message, and exits |
| anything else | Shows the message content |

Supported commands:

| Command | Description | Example |
|---|---|---|
| `conn$ name` | Connect to the chat with a name | `conn$ Alice` |
| `say$ msg` | Send a message to everyone in your room | `say$ Hello everyone!` |
| `sayto$ name msg` | Send a private message to one client | `sayto$ Bob How are you?` |
| `mute$ name` | Stop receiving messages from a client | `mute$ Bob` |
| `unmute$ name` | Start receiving their messages again | `unmute$ Bob` |
| `rename$ name` | Change your name | `rename$ Alice123` |
| `disconn$` | Disconnect from the server | `disconn$` |
| `kick$ name` | Remove a client (admin only) | `kick$ Bob` |
| `join$ room` | Move to a chat room (extension) | `join$ games` |
| `rooms$` | List rooms in use (extension) | `rooms$` |

### Server Requirements

Server threads:

| Thread | Description |
|---|---|
| Listener thread | Receives every UDP packet, copies it into a newly allocated `request_t`, and starts a handler thread |
| Handler threads | One detached thread per request. Splits the request at the first `$` and calls the matching `handle_*` function |
| Monitor thread | Wakes every `CHECK_INTERVAL` seconds, pings inactive clients and removes those that do not reply |

Each request gets its own `malloc`'d copy of the message and the sender's address. Without this, the listener's next `udp_socket_read` could overwrite the buffer before the handler thread had read it.

Connected clients are stored in a linked list. Each node holds the client's address (IP and port), name, current room, mute list, last activity time, ping state and position in the heap.

Server actions:

| Request | Server action | Response |
|---|---|---|
| `conn$` | Checks the name (one word, up to 31 characters, not taken), adds the client to the list and the heap | `conn$ Hi name, ...` then the room's history |
| `say$` | Sends to everyone in the sender's room except those who muted the sender, and saves it in the room's history | `say$ sender: message` |
| `sayto$` | Sends only to the named recipient, unless they muted the sender | `sayto$ sender (private): message` |
| `mute$` | Adds the name to the requester's mute list | None |
| `unmute$` | Removes the name from the requester's mute list | None |
| `rename$` | Checks the new name and updates it | `rename$ You are now known as name` |
| `disconn$` | Removes the client from the list and the heap | `disconn$ Disconnected. Bye!` |
| `kick$` | Admin only: removes the target, tells them, and tells their room | `kick$ ...` to the target, `say$ name has been removed from the chat` to the room |
| `join$` | Moves the client to a room, tells the old and new rooms, sends the new room's history | `join$ You are now in room name` |
| `rooms$` | Counts the members of each room | `rooms$ Rooms in use: games (2) lobby (1)` |
| `ret-ping$` | Counts as activity (see Remove Inactive Clients) | None |

Any request from a client that has not connected, or with an unknown type or no `$`, gets an `err$` reply.

**Admin:** only a client on port 6666 can use `kick$`. The server checks this with `ntohs(req->client_address.sin_port) == ADMIN_PORT`. Other clients get `err$ Only the admin can kick clients`. The admin cannot kick itself.

### Synchronization Requirements

**The brief allows the pthread reader-writer lock or building our own; we built ours from semaphores following lecture 8.** The client list and the min-heap are protected by the reader-writer lock from two semaphores:

```c
sem_t w_lock, lock;
int num_readers = 0;

void reader_lock()
{
    sem_wait(&lock);
    num_readers++;
    if (num_readers == 1)
    {
        sem_wait(&w_lock);
    }
    sem_post(&lock);
}
```

- `lock` protects `num_readers`.
- `w_lock` is held by a writer, or by the group of readers. The first reader takes it and the last reader releases it.
- Both semaphores start at 1 (`sem_init(&lock, 0, 1)` and `sem_init(&w_lock, 0, 1)` in `main`).

| Operation type | Requests |
|---|---|
| Reader | `say$`, `sayto$`, `rooms$` |
| Writer | `conn$`, `mute$`, `unmute$`, `rename$`, `disconn$`, `kick$`, `join$`, updating a client's activity time, the monitor thread |

Name checks and the matching change happen inside the same writer lock, so two clients cannot take the same name at the same moment. Every early `return` releases the lock first.

**Other locks:**

| Lock | Type | Protects |
|---|---|---|
| `history_lock` | `pthread_mutex_t` | The room list and each room's history buffer |
| `ui_lock` (client) | `pthread_mutex_t` | All ncurses calls, because ncurses is not thread-safe and both client threads draw on the screen |

**Lock order:** when two locks are needed, the reader-writer lock is always taken before `history_lock`. Following one fixed order means the threads cannot deadlock.

### History at Connection

New clients receive the last **15** broadcast messages of the room they enter.

- Each room has a circular buffer: an array of 15 messages, `history_head` (where the next message goes) and `history_count` (how many are stored).
- Adding a message: write it at `history_head`, then `history_head = (history_head + 1) % HISTORY_SIZE`. The 16th message overwrites the oldest.
- Sending history: start at the oldest message, `(history_head - history_count + HISTORY_SIZE) % HISTORY_SIZE`, and send `history_count` messages in order, each as `history$ ...`.
- History is sent while the server still holds the writer lock from `conn$` (or `join$`). No `say$` can run at the same time, so a new client never receives a message twice or out of order.

### Remove Inactive Clients

| Parameter | Value |
|---|---|
| Inactivity threshold | 300 seconds (5 minutes) |
| Ping timeout | 10 seconds |
| Check interval | 5 seconds |

**Activity:** every request from a connected client, including `ret-ping$`, sets its `last_active` time and clears its `pinged` flag.

**Min-heap:** clients are also stored in a min-heap ordered by `last_active`, so the longest-idle client is always at `heap[0]`.

- The heap is a fixed array, `client_node_t *heap[MAX_CLIENTS]`. For entry `i`, the parent is at `(i - 1) / 2` and the children are at `2i + 1` and `2i + 2`.
- Each client node stores its `heap_index`, so its entry can be found straight away.
- `heap_insert` is called in `add_client`, and `heap_remove` in `remove_client` (before the node is freed).
- When a client is active, its time only gets later, so its entry is moved down with `heap_down`.
- The heap is protected by the same writer lock as the client list.

**Monitor thread:** every `CHECK_INTERVAL` seconds, it takes the writer lock and walks the heap from the root:

1. A client idle for longer than the threshold and not yet pinged is sent `ping$`.
2. A client that was pinged more than `PING_TIMEOUT` seconds ago is added to an expired list.
3. The walk stops going down a branch as soon as it reaches a client who is not idle. In a min-heap, everyone below that client was active even more recently, so only idle clients are ever checked.

The expired clients are then removed, told `kick$ ... for inactivity`, and their room is told. The client replies to `ping$` automatically, so a user who is just reading is never removed.

## Extensions

### Chat Rooms

This is one of the further enhancements suggested in the brief. Clients can create and join chat rooms, and messages stay within a room.

- Every client starts in the room `lobby`.
- `join$ room` moves a client to a room, creating it if needed. The old room is told `name has left the room`, the new room is told `name has joined the room`, and the client receives that room's history.
- `say$` only reaches clients in the same room.
- `sayto$` works across rooms, because it is a private message to a named person.
- Each room has its own 15-message history buffer.
- `rooms$` lists every room in use with its number of members.
- Kick and inactivity notices are sent to the removed client's room.

Rooms are kept in a linked list of `room_t` structures, protected by `history_lock`.

### User Interface

The brief asks for either a split terminal or two terminals (with `iChat.txt` and `tail -f`). We built the split terminal with the **ncurses** library, and added scrollback and timestamps:

```
[15:47] Hi tui, you have successfully connected to the chat (room: lobby)
[15:47] (earlier) alice: old message
[15:47] alice: live message
============================================================
> say$ half typed
```

- The chat area is an ncurses pad with 5000 lines, so earlier messages can be scrolled back with the up and down arrow keys.
- Each message is shown with an `[HH:MM]` timestamp.
- The input line is a separate one-line window, so incoming messages never overwrite what the user is typing.
- ncurses is not thread-safe and both client threads draw on the screen, so every ncurses call is made while holding `ui_lock`.
- The sender checks for keys without waiting, and pauses for 10 ms outside `ui_lock` when there is no key. This gives the listener a chance to take the lock and draw new messages straight away.

### Extra Features

These were not required by the brief:

| Feature | Description |
|---|---|
| Name checks | Names and room names must be one word of up to 31 characters, so `sayto$ name message` can always be split correctly |
| Reader-writer lock from semaphores | Built by hand from the Lecture 8 design instead of using the pthread library version |
| History sent under the lock | New clients never receive history duplicated or out of order |
| Heap walk with pruning | The monitor only visits idle clients, and pings every idle client in the same check |
| Automatic ping reply | The client answers `ping$` without the user doing anything |

## Design Decisions and Known Limitations

- **Mutes are stored by name.** As a result, a muted client can escape the mute by renaming, a name that does not exist can be muted, and a mute stays attached to a name after that client leaves.
- **Readers have priority.** The reader-writer lock lets new readers enter while other readers hold it, so under very heavy `say$` traffic a writer such as `conn$` could wait a long time.
- **Fixed limits:** the heap holds at most `MAX_CLIENTS` (256) clients. Further `conn$` requests get `err$ The server is full`.
- **Rooms are never deleted**, even when empty.
- **UDP is not reliable.** A lost packet is not sent again (reliable delivery is a separate suggested enhancement that was not implemented).

## Summary Table

| Feature | Status |
|---|---|
| **Core features** | |
| UDP client-server communication | Fully implemented |
| Client sender and listener threads | Fully implemented |
| Server thread per request | Fully implemented |
| `conn$`, `say$`, `sayto$`, `disconn$` | Fully implemented |
| `mute$`, `unmute$`, `rename$` | Fully implemented |
| Admin `kick$` on port 6666 | Fully implemented |
| Reader-writer lock (semaphores) | Fully implemented |
| History at connection (circular buffer) | Fully implemented |
| Remove inactive clients (min-heap, ping) | Fully implemented |
| **Extensions** | |
| Chat rooms | Fully implemented |
| ncurses split-terminal interface with scrollback and timestamps | Fully implemented |
| **Extra features** | |
| Name checks | Fully implemented |
| Heap walk with pruning | Fully implemented |
| Automatic ping reply | Fully implemented |
| Automated test script | Fully implemented |

## References

- Man pages: `socket`, `bind`, `sendto`, `recvfrom`, `pthread_create`, `pthread_detach`, `pthread_mutex_lock`, `sem_init`, `sem_wait`, `sem_post`, `ncurses`
- Lecture materials: Lectures 5–8 (concurrency and synchronization), Lecture 9 (priority queues), Lectures 15–16 (networking)
- Assignment 2 specification
