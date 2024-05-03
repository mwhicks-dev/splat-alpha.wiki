# Requirements

## Functional

F4.1 SPlat must implement an invisible SpawnPoint type Asset. (NF1, NF8)

F4.2 SPlat must implement an invisible DeathZone type Asset which teleports a Character to a SpawnPoint upon collision. (NF1, NF8)

F4.3 SPlat must implement an invisible SideBoundary type Asset. (NF1, NF8, NF9)

F4.4 SPlat must implement side-scrolling centered around a particular character. (NF9)

## Non-Functional

NF1 SPlat's game model objects must inherit from a base class, which must either be or inherit one of sf::RectangleShape or sf::CircleShape.

NF8 SPlat's Assets must be managed by a runtime game object model.

NF9 SPlat must use SideBoundary Assets to implement side-scrolling.

C1 SPlat is to be implemented as a C++ program.

C2 SPlat's core functionality is to be implemented via the SFML multimedia library.

C3 SPlat's networking functionality is to be implemented via the ZMQ networking library.

## Constraints

# Analysis

For the most part, this iteration is just client-side enhancements... which should be pretty easy! Thanks to all of the work I did in [Iteration 2.5](https://github.com/mwhicks-dev/SPlat/wiki/Iteration-2.5:-Asset-Component-Workshop), extending my GameObjectModel is now easier than ever.

## Game Object Model Updates

I will have a new flag for SPlat::Assets, `loaded: bool`, which denotes whether or not it is included in the routine updates at all. Anything that is loaded will check client-side for collisions and things like that as usual. This will be false by default, and will be set through a SpawnEvent (see below). I will also implement a `drawable: bool` state, which similarly determines whether or not to draw an asset that is loaded. loaded is checked first, then drawable.

New Asset types, as denoted in the requirements, are Spawnpoint, DeathZone, and SideBoundary. The Spawnpoint Asset will be server-sided, while the DeathZone and SideBoundary will be client-sided. This allows for the client to track its own boundary values and side-scrolling without much overhead in the server, or other clients.

## Event Updates

I will also be implementing a couple new events: SpawnAsset and DespawnAsset. SpawnAsset will move the targeted Asset to the Spawnpoint in the server, and set the `loaded` flag to true, while DespawnAsset will just set `loaded` to false. These will be pushed to other clients, and the source client, through the routine update events; unlike other client-side events, this one will not actually be represented in the client until it is pushed through the routine update.

Sidescrolling is something I plan to do last. This will be a purely client-sided event, and it will set a Client offset-value as appropriate. I plan to have the SideBoundary and DeathZone not be drawable. The actual event that is raised will change the offset, or raise a server-side DespawnAsset respectively. If the controlled character is unloaded, the client will be able to raise a SpawnAsset event by pressing the spacebar. Depending on which SideBoundary the Client conflicts with, it will set a `sf::Vector2f offset` in the Client which is used when drawing drawable assets. (They will, of course, be offset by the offset.)

The position/size of SideBoundary will be changed whenever a collision occurs. For the left SideBoundary, only the size needs to be changed, but for the right SideBoundary, the size needs to be change first, then the position. These will be determined relative to the arch-specific max and min float values, respectively.

## Event Handlers

I mentioned that SideBoundary and DeathZone will be purely client-sided. As a result of this, the handlers in the client-side will have the relevant details, while the server-side handlers don't do anything at all (just return 200/OK with Response::ContentType::None). Similarly, SpawnAsset and DespawnAsset events will not actually do anything on the client-side, but will have implications in the server handlers.