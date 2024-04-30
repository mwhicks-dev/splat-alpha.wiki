# Requirements

F3.1 SPlat must implement a networked server. (NF6, NF11)

F3.2 SPlat must implement reusable interfaces through which to communicate game objects. (NF11)

F3.3 SPlat client must use a Timeline to distinguish between client-controlled and externally controlled model objects.

F3.4 SPlat must implement client-side pausing/unpausing with respect to client-controlled model objects only.

NF6 SPlat's server implementation must be able to handle at least 3 simultaneous clients.

NF11 SPlat's server must ensure that the movement of any client-side objects is reflected in all connected clients.

C1 SPlat is to be implemented as a C++ program.

C2 SPlat's core functionality is to be implemented via the SFML multimedia library.

C3 SPlat's networking functionality is to be implemented via the ZMQ networking library.

# Analysis

## High-level Updates

There are a few different high-level subtopics to expand upon for Iteration 3. We will visit each of them twice; once to enforce the existing Client-style setup into its shape, and once to implement the server-side implementation.

### Client and Config concretes

Right now, Client uses Config which does client-side things. We must instead change Client to extend some SPlatEntrypoint class, which in turn uses a ConfigInterface implemented by a ClientConfig. This will allow for Server to extend SPlatEntrypoint and use a ServerConfig implementation for its ConfigInterface. This is important, as it will allow for us to independently develop the Client and Server at the highest level, while following the same overarching policy. For instance, while Client needs two Listeners, one for HID interrupts and one for externally passed events, Server only needs the latter.

This will result in the following changes for the extisting Config/Client setup from [Iteration 2.5](https://github.com/mwhicks-dev/SPlat/wiki/Iteration-2.5:-Asset-Component-Workshop):
* Config is no longer a singleton. Instead, Client composes a Config (then ConfigInterface implemented by ClientConfig) at start-up.
* Config is separated into an interface and a concrete: ConfigInterface and ClientConfig implements ConfigInterface.
* Client is separated into an abstraction and a concrete: Entrypoint and Client implements Entrypoint.
* Framerate limit should be worked into the TimingConfig implementation (then refactored to ClientTimingConfig).

Here is a high-level design reflecting how these components will be implemented: ![high-level I3 client/config dependencies](https://github.com/mwhicks-dev/SPlat/blob/main/uml/client_config_i3_design.png?raw=true)

### Listener and Controller interface

Listener and Controller will soon both be (priority) queue-based interfaces that handle the processing and retrieval of events. Listener will be responsible for a priority queue of Commands of some subset of types, dispatching them using an EventHandlerInterface (more on this later) in order of time received. On the other hand, Controller will be a pair of outbound and inbound controller interfaces which handle the sending and receiving of commands in a manner that collaborates with REQ-REP and PUB-SUB chains depending on the implementation. The SPlatEntrypoint implementation will totally control this workflow.

Here is another high-level redesign: ![high-level listener/controller redesign](https://github.com/mwhicks-dev/SPlat/blob/main/uml/controller_listener_i3_redesign.png?raw=true)

## Low-level Updates

A lot of the "refactoring" type work will be handled by those high-level changes described. Instead, most of the low-level details are to do with
1. cleaning up the Event interface and incorporating EventHandler interface
2. refactoring deprecated events, or adding new events for things like client-server connection and disconnection as needed

### Event Interface

The "event interface" isn't an interface, which is a problem. It's _okay_, but since the scope of events is changing, this should be changed a little bit too. I would of course still like events to be flexible, but I also want for them to be nice and modular! Right now, they are not.

The Command unit is the main, non-volatile thing that I am not going to change. Now, instead of the Event units being responsible for the dispatch and handling of the actual event, it is just a wrapper for the Command containing the sender and (anchor) creation time as "headers". Event objects are serialized, then sent and received, by Controller implementations, and then given to Listeners to actually process.

Instead, an EventHandler interface is created that is responsible for the processing of events. Each Listener will contain a mapping of string (command type) to handler, which takes a string (command args) and returns nothing. This handler is abstract, so implementations can process and raise events, all in one place. This allows for EventHandler to know about Listener, which is nice for things like hardware interrupts which will only happen in Client and will in turn cause some other update to occur.

Event::Handler namespace will be added for EventHandler and its implementations, since there may be a lot of them!

Here is a high-level design of the changes to the SPlat::Event namespace along with some notes.

![iteration 3 event redesign](https://github.com/mwhicks-dev/SPlat/blob/main/uml/event_i3_redesign.png?raw=true)

Low-level design

### Refactoring

I need to refactor all of my events, which is nice since a lot of them are unused or deprecated anyways. This new setup should make any future changes a lot easier. I will keep concretes out of my refactored design so that it is a little more manageable.

## Design

A lot of high-level desing has been provided above. UML will go in this section.

TBD