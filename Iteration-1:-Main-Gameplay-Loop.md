# Requirements

## Functional Requirements

F1.1 SPlat must implement a visible Character type Asset. (NF1, NF8, NF10)

F1.2 SPlat must implement a visible StaticPlatform type Asset. (NF1, NF8)

F1.3 SPlat must implement a visible MovingPlatform type Asset, which moves without user input. (NF1, NF2, NF8)

F1.4 SPlat's client must display as an SFML window. (NF3)

F1.5 SPlat's client must respond to keyboard interrupts to move a designated Character. (NF3)

F1.6 SPlat's client must implement collision detection. (NF3)

## Nonfunctional Requirements

NF1 SPlat's game model objects must inherit from a base class, which must either be or inherit one of sf::RectangleShape or sf::CircleShape.

NF2 MovingPlatforms should be provided with an algorithm which predicts its movement.

NF3 SPlat must be multi-threaded, with at least two threads handling regular update tasks.

NF8 SPlat's Assets must be managed by a runtime game object model.

## Constraints

C1 SPlat is to be implemented as a C++ program.

C2 SPlat's core functionality is to be implemented via the SFML multimedia library.

# Analysis

SPlat will function off of a runtime object-centric game object model, as our Asset classes need to inherit sf::RectangleShape anyways to satisfy CSC 481 requirements. Of course, we will implement a Character, Platform, and MovingPlatform class from our Asset parent.

Each type of Asset will have an integer priority (for flexibility) determining how they should resolve collisions with other objects of the same type. Thankfully, this is easy for this iteration -- the only objects that can collide will be characters and platforms! Following Unix conventions, lower values will be considered higher priority; as such, Character::getValue() will return 0, MovingPlatform::getValue() will return -1, and Platform::getValue() will return -2. That is, Characters must move to resolve collisions with all Platforms, not the other way around. Similarly, MovingPlatforms must resolve around Platforms.

Any Asset can be "on top of" another Asset with a higher priority. In this case, the lower priority Asset will too move when that higher priority Asset moves; since objects must be checked for collisions whenever they move anyways, this should not cause any search problems.

Platform and MovingPlatform will share more properties than just this, so MovingPlatform will consequently extend Platform. Both will be concrete, but MovingPlatform will contain necessary mechanisms for movement. However, the actual movement of the MovingPlatform will be orchestrated by its owner; serializing functions is not something I am interested in doing, so I would prefer not to have to work around this later.

For now, we will implement two gameplay loops: One to control the sf::RenderWindow (the main loop), and one to perform updates to Assets (the threaded loop). Each will communicate with my runtime game object model, which will be a synchronized class of static members, and will sit below the two gameplay loops, not actually running on its own.

The game object model will contain an unordered map of long IDs to Asset references, each of which will be freed when the window is closed for any reason. When reading these Assets, however, their reference will not be returned; instead, a copy of their state will be returned, and updates must be made using static GOM methods. This strictly enforces the use of this interface to make changes to Assets, which reinforces synchronization and our layered model.

To best write an extensible way to handle keyboard inputs, we will do some very limited Iteration 5 things -- namely, writing events for keyboard interrupts -- these will be translated to some other generic movement command that will then be caught and processed by the controller loop. Really, the controller loop will continually just process events until there are no more events to process, and that is its whole job. I will code some switch function that recursively processes events until it is done.

_Update: 4/8_

Some changes have been made to the previous design to ensure that assets and events are serializable; this mostly boils down to reducing runtime the need for runtime polymorphism and pointers.

For SPlat::Assets, all that has changed for now is that Asset::standing_on is of type sizet instead of SPlat::Asset*. This ensures that it is easy to serialize; since all Assets must have an ID anyways, we will say that it has a default standing_on value of its own ID, which indicates that it is standing on nothing.

It is part of our [non-functional requirements](https://github.com/mwhicks-dev/SPlat/wiki/Requirements#nonfunctional-requirements) that our game model objects must inherit from an Asset base class, so I will keep the `Asset::get_priority` function, but too add a unique (constant) string identifier so that the concrete types are transportable. This must be carefully tested to ensure that concrete types are serialized and deserialized appropriately, ideally without additional user input. Perhaps some substring matching shenanigans can be done to get around this.

Events now contain only a string type and string arguments. The Event class will exist within its own header file, and any specific event will be written in its own, separate header file. Really, this provides a way for which specific event types "implement" an event; if an event is passed that does not have a handler, or does not have correctly passed arguments, an error will be raised. This is like trying to instantiate a type that does not exist.

The args string will be a `cereal`-encoded JSON string, generated from a `struct` found in the respective header definition. Through this we find a mechanism to implement runtime polymorphism without inheritance; the header files must include a handler function which, given a type string, will deserialize the args string as appropriate and handle whatever needs to be done. Of course, common events will be included here in the core library.

The Serialization header file contains external serialization functions on all relevant classes; namely, we must write our own serialization for sf::Vector2f, if not sf::Vector2<T>, followed by SPlat::Asset and SPlat::Event types, and finally each individual event's struct arguments.

_Update: 4/11_

On top of the events sourcing framework, I am also going to add a `SPlat::Listener` class. There will be two Singleton classes -- `SPlat::ForegroundListener` and `SPlat::BackgroundListener` -- each of which will contain a queue of `SPlat::Event`s to be dispatched in every relevant caller loop.

The `SPlat::ForegroundListener` will be told to dispatch once every `SPlat::Client` loop, at which point all enqueued events will then be processed in a thread. The `SPlat::BackgroundListener` will be dispatched independently by the `SPlat::Controller` loops. This allows some leniency of event processing -- if too many events are queued to be handled in a timely manner, then multiple `SPlat::Listener` threads can work on them together.

`SPlat::Event`s will now be "raised" on construction; each `SPlat::Event` must pass itself to the appropriate `SPlat::Listener` upon its construction. This will be changed before networked features are added, though external events _should_ all be passed as background events anyways, so it may not need to be.

_Update 4/19_

Small, quality-of-life changes for Events hierarchy. Namely more consistent setups and organized workflows. This should streamline future events' creation and give me a more solid base from which to work, which is nice.

`SPlat::Listener` is now in the main `SPlat` namespace as it exists independently of its events. `SPlat::Events::Event` now made abstract with `raise(void): void` being pure virtual. Instead, the `raise` behavior is now implemented by two `SPlat::Events::ForegroundEvent` and `SPlat::Events::BackgroundEvent` interfaces, each of which point to the `SPlat::ForegroundListener` and `SPlat::BackgroundListener` respectively.

While I would like to have concrete event types declare their handler, this does not work well with networked compatibility; each running program must know what to do with event types at the very beginning of runtime, as it is not guaranteed that a concrete event type will be ran in that program before it is received externally.

Externally received events will be processed as background events. There are no external events that should be foreground events anyways. Later, the `SPlat::Events::BackgroundEvent` will pass themselves to an outgoing network interface when raised.

# Design

![iteration 1 uml](https://github.com/mwhicks-dev/SPlat/blob/main/uml/splat_i1.png?raw=true)

Note: All of the specific Event types implement the Event interface, and `Event::raise(void): void` will pass a Command to a singleton Listener to be processed using a short-term event sourcing strategy.

Diagrams are exporting weird so some lines are being cut off. Sorry about that.