# Requirements

## Functional Requirements

F2.1 SPlat must implement a Timeline class which explicitly represents time.

F2.2 SPlat must implement client-side pausing and unpausing.

## Non-functional Requirements

NF4 SPlat's Timeline class must be flexible enough to represent both real and local time.

NF5 SPlat's Timeline class must be used to update Asset position based on a velocity vector.

NF14 SPlat's game objects must only move using a velocity.

## Constraints

C1 SPlat is to be implemented as a C++ program.

C2 SPlat's core functionality is to be implemented via the SFML multimedia library.

# Analysis

This is a much smaller implementation as I have a lot of work to do in the first couple of days of finals.

We will begin by implementing our Timeline class, of course, first. This will be based on a couple of lectures with some extra consideration taken into functional decomposition and separating mutable/immutable flows. This timeline will be concrete, but it will have a virtual `get_time` function such that this may be overridden by anchor timelines (which use different mechanisms; system timeline uses chrono stuff, and so on).

Our Client will contain an anchor timeline that will be used elsewhere. Every executable compiled to run together should have the same anchor timeline, and this should _probably_ be implemented as a real-time Timeline, but that's not really my job. This anchor timeline will be used for, among other things, handling velocity updates: instead of simply adding the velocity to the position, we will make this a factor of the current anchor time minus the last updated time. These latter of these will need to be stored in an asset, and will be changed every update.

Commands will now also contain an anchor timestamp. This will allow us to replay them, something we need to implement later.

MovingPlatforms will use Timeline referencing instead of naive ticks_til_next flows that they currently use.

Our core display loop will also use a Timeline. Namely, we will interrupt the control structure, and have it block until the loop time has incremented. This will be done by taking a FPS input, figuring out how many `time_t` are equivalent to the time between them, and setting that to be the loop's tic size. Then, at the end of each display iteration, we can block until the display loop has incremented just once. (delta time will be taken from real time, as all real time difference should be the same between updates.)

# Design

![iteration 2 UML](https://github.com/mwhicks-dev/SPlat/blob/main/uml/splat_i2.png?raw=true)