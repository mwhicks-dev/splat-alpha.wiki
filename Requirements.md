# Requirements

This project began as my term assignment for CSC 481. On this page, I enumerate overall requirements, which I will subsequently tackle in iterations.

## Functional Requirements

## Iteration 1: Main Gameplay Loop

F1.1 SPlat must implement a visible Character type Asset. (NF1, NF8, NF10)

F1.2 SPlat must implement a visible StaticPlatform type Asset. (NF1, NF8)

F1.3 SPlat must implement a visible MovingPlatform type Asset. (NF1, NF2, NF8)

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

FR5.1 SPlat must implement an Event class which is able to both nominally and ordinally identify gameplay events.

FR5.2 SPlat must natively include events for character collision, character death, character spawn, and (some) keyboard interrupts.

FR5.3 SPlat must implement a system which determines what SPlat engine components handle (are registered to) Events.

FR5.4 SPlat must implement a system to transform keyboard and server interrupts into a form that the relevant engine components can understand.

FR5.5 SPlat must implement a mechanism through which transformed Events may be handed off to their registered engine components.

## Iteration 6: Scripting

F6.1 SPlat must implement a ScriptManager with the ability to handle/raise events and modify game objects using scripts.

F6.2 SPlat's ScriptManager must support handling of chord inputs (two or more key presses raising an event different than its component presses).

## Stretch Goals

Stuff from 581-only components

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

## Constraints

C1 SPlat is to be implemented as a C++ program.

C2 SPlat's core functionality is to be implemented via the SFML multimedia library.

C3 SPlat's networking functionality is to be implemented via the ZMQ networking library.

C4 SPlat's script management is to be implemented via the V8 library.