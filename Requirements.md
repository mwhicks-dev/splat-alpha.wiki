# Requirements

This project began as my term assignment for CSC 481. On this page, I enumerate overall requirements, which I will subsequently tackle in iterations.

## Functional Requirements

F. SPlat must implement a Timeline class which explicitly represents time.

F. SPlat must implement client-side pausing and unpausing.

F. SPlat must implement a client-server setup.

F. SPlat's client must display as an SFML window.

F. SPlat must implement a visible Character type Asset.

F. SPlat must implement a visible StaticPlatform type Asset.

F. SPlat must implement a visible MovingPlatform type Asset.

F. SPlat must implement an invisible SpawnPoint type Asset.

F. SPlat must implement an invisible DeathZone type Asset which teleports a Character to a SpawnPoint upon collision.

F. SPlat must implement an invisible SideBoundary type Asset.

F. SPlat must implement side-scrolling centered around a particular character.

F. SPlat must implement its own Event and EventManager to handle gameplay events.

F. SPlat must implement a ScriptManager with the ability to handle/raise events and modify game objects using scripts.

F. SPlat's ScriptManager must support handling of chord inputs (two or more key presses raising an event different than its component presses).

## Nonfunctional Requirements

NF. SPlat's game model objects must inherit from a base class, which must either be or inherit one of sf::RectangleShape or sf::CircleShape.

NF. SPlat must be multi-threaded, with at least two threads handling regular update tasks.

NF. SPlat's Timeline class must be flexible enough to represent both real and local time.

NF. SPlat's Timeline class must be used to update Asset position based on a velocity vector.

NF. SPlat's server implementation must be able to handle at least 3 simultaneous clients.

NF. SPlat's client-side pausing/unpausing must be implemented using a Timeline.

NF. SPlat's Assets must be managed by a runtime game object model.

NF. SPlat must use SideBoundary Assets to implement side-scrolling.

NF. SPlat's client must keep of a single client-side Character object that is controlled through its HID.

NF. SPlat's server must ensure that the movement of any client-side objects is reflected in all connected clients.

NF. SPlat must implement classes to handle mechanisms to...
* ...identify specific events (representation)
* ...determine which engine systems or game objects handle represented events (registration)
* ...receive events after they have occurred (raising)
* ...dispatch events to their registered receivers (handling)

NF. SPlat must implement character collision/death/spawn and user input must be implemented using its event handlers

NF. Event handling must be extensible to a networked client-server environment.

NF. SPlat's game objects and events must be serializable in some way.

## Constraints

C. SPlat is to be implemented as a C++ program.

C. SPlat's core functionality is to be implemented via the SFML multimedia library.

C. SPlat's networking functionality is to be implemented via the ZMQ networking library.

C. SPlat's script management is to be implemented via the V8 library.