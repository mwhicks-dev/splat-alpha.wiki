# Requirements

This project began as my term assignment for CSC 481. On this page, I enumerate overall requirements, which I will subsequently tackle in iterations.

## Functional Requirements

## Iteration 1: Main Gameplay Loop

F1.1 SPlat must implement a visible Character type Asset. (NF1, NF8, NF10)

F1.2 SPlat must implement a visible StaticPlatform type Asset. (NF1, NF8)

F1.3 SPlat must implement a visible MovingPlatform type Asset, which moves without user input. (NF1, NF2, NF8)

F1.4 SPlat's client must display as an SFML window. (NF3)

F1.5 SPlat's client must respond to keyboard interrupts to move a designated Character. (NF3)

F1.6 SPlat's client must implement collision detection. (NF3)

## Iteration 2: Time and Velocity

F2.1 SPlat must implement a Timeline class which explicitly represents time. (NF4, NF14)

F2.2 SPlat must implement client-side pausing and unpausing. (NF4, NF5)

## Iteration 3: Client-Server Features

F3.1 SPlat must implement a networked server. (NF6, NF11)

F3.2 SPlat must implement reusable interfaces through which to communicate game objects. (NF11)

F3.3 SPlat client must use a Timeline to distinguish between client-controlled and externally controlled model objects.

F3.4 SPlat must implement client-side pausing/unpausing with respect to client-controlled model objects only.

## Iteration 4: Gameplay Object Extensions

F4.1 SPlat must implement an invisible SpawnPoint type Asset. (NF1, NF8)

F4.2 SPlat must implement an invisible DeathZone type Asset which teleports a Character to a SpawnPoint upon collision. (NF1, NF8)

F4.3 SPlat must implement an invisible SideBoundary type Asset. (NF1, NF8, NF9)

F4.4 SPlat must implement side-scrolling centered around a particular character. (NF9)

## Iteration 5: Event Processing

FR5.1 SPlat must implement an Event class which is able to both nominally and ordinally identify gameplay events. (NF12, NF13)

FR5.2 SPlat must natively include events for Asset collision, Character death, Character spawn, and (some) keyboard interrupts.

FR5.3 SPlat must implement a system which determines what SPlat engine components handle (are registered to) Events.

FR5.4 SPlat must implement a system to transform keyboard and server interrupts into a form that the relevant engine components can understand.

FR5.5 SPlat must implement a mechanism through which transformed Events may be dispatched to their registered engine components. (NF15)

## Iteration 6: Scripting

F6.1 SPlat must implement a ScriptManager with the ability to process JavaScript scripts.

F6.2 SPlat's ScriptManager must be capable of modifying Assets during regular update cycles using scripts.

F6.3 SPlat's ScriptManager must be capable of raising Events using scripts.

F6.4 SPlat's ScriptManager must be capable of handling Events using scripts.

F6.5 SPlat's ScriptManager must be able to handle compound Events -- in particular, either chords or sequences of keyboard interrupt events -- to raise events different than those raised by its constituent interrupts.

## Iteration 7: Extensions

F7.1 SPlat's server must support an arbitrary number of clients.

F7.2 SPlat's server must allow clients to set the speed of their own gameplay loop. (NF16)

F7.3 SPlat must implement at least two different strategies to communicate information between the client and the server.

F7.4 SPlat must implement timers which record and report real time spent waiting on synchronized components.

F7.5 SPlat must implement an event which starts and stops recordings for a replay. (NF17)

F7.6 SPlat must implement an event which begins the most recently stopped recording. (NF17, NF18, NF19, NF20)

## Nonfunctional Requirements

NF1 SPlat's game model objects must inherit from a base class, which must either be or inherit one of sf::RectangleShape or sf::CircleShape.

NF2 MovingPlatforms should be provided with an algorithm which predicts its movement.

NF3 SPlat must be multi-threaded, with at least two threads handling regular update tasks.

NF4 SPlat's Timeline class must be flexible enough to represent both real and local time.

NF5 SPlat's Timeline class must be used to update Asset position based on a velocity vector.

NF6 SPlat's server implementation must be able to handle at least 3 simultaneous clients.

NF7 SPlat's client-side pausing/unpausing must be implemented using a Timeline.

NF8 SPlat's Assets must be managed by a runtime game object model.

NF9 SPlat must use SideBoundary Assets to implement side-scrolling.

NF10 SPlat's client must keep of a single client-side Character object that is controlled through its HID.

NF11 SPlat's server must ensure that the movement of any client-side objects is reflected in all connected clients.

NF12 Event handling must be extensible to a networked client-server environment.

NF13 SPlat's game objects and events must be serializable in some way.

NF14 SPlat's game objects must only move using a velocity.

NF15 SPlat's event management protocol should dispatch events with higher priority first.

NF16 SPlat's client must use its Timeline to determine how often to send 0MQ messages.

NF17 SPlat's client must leverage events and timelines to implement its replay system.

NF18 SPlat's replay system need only store a single replay at a time.

NF19 SPlat's replay system should be completely client-side, and as such should not impact server or cousin clients' gameplay loops.

NF20 SPlat's replays should perform a client-side pause while the replay plays. If the client was not paused beforehand, then it should too be unpaused once the replay finishes.

## Constraints

C1 SPlat is to be implemented as a C++ program.

C2 SPlat's core functionality is to be implemented via the SFML multimedia library.

C3 SPlat's networking functionality is to be implemented via the ZMQ networking library.

C4 SPlat's script management is to be implemented via the V8 library.