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

# Design

![iteration 1 initial uml](https://github.com/mwhicks-dev/SPlat/blob/main/uml/splat_i1_initial.png?raw=true)