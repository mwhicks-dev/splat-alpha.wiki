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