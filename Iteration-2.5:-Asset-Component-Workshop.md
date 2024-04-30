# Analysis

One of our initial requirements is that our `SPlat::Asset` class must extend either `sf::RectangleShape` or `sf::CircleShape`, but I have requested instead that I may decouple these two. However, our system has now reached a point where this data structure cannot effectively integrate with the surrounding architecture. There are two reasons for this. One of them is that, as we continue to add more functionality, we need to consider as well the SOLID principles which should be considered in design.

## Single Responsibility Principle

Currently, the `SPlat::Asset` is responsible for the following three features:
1. Tracking its own data and state;
2. Tracking state related to loosely coupled Assets, and raising events for them when necessary;
3. Raising events as required by `SPlat::TickEvent`s.

It would be best to keep the core data in one place, and have any relevant manipulations be done separate interfaces as needed, managed by a Facade for these `SPlat::Asset` subcomponents. This gives several benefits:
- Coherency of `SPlat::Asset` as a whole is increased, as it has less state.
- No accidental duplication as each interface has its own set of separate responsibilities.
- Extending `SPlat::Asset` is easier, as the class is more modular.
- The `SPlat::Asset` subcomponents can be tested more thoroughly, and if implemented as interfaces, interchanged at will. (Such as for things like collision.)
- Since each subcomponent can control its own flow of control, synchronization is easier.

Each of these will come up in a later point. As far as SRP goes, the primary benefit is that the use of subcomponents ensure that each use case for the `SPlat::Asset` can have its own independently developable component.

## Open Close Principle

Because the code for `sf::RectangleShape` is from an external source, it does not always collaborate effectively with a multi-threaded platform, resulting in several necessary changes needed for longer-term support. Restructuring `SPlat::Asset` so that it contains an `sf::RectangleShape` would mitigate this issue by allowing core properties to be maintained by the `SPlat::Asset`, but manipulated by its components -- particularly, synchronizing structures used by external objects would be useful.

As mentioned previously, separating `SPlat::Asset` into subcomponents would simplify workflows used to extend `SPlat::Asset` as well, without requiring modification of existing pieces. Indeed, breaking the subcomponents into small enough submodules would ensure this.

## Liskov Substitution Principle

The main LSV violation that `SPlat::Asset` has is that `SPlat::MovingPlatform` is not really substitutable for `SPlat::Platform`. They're both a proper subtype of `SPlat::Asset`, though. Partially with this in mind, I would like to create new `SPlat::Model::Static` and `SPlat::Model::Moving` interfaces (or at least the latter!) which better represents the different behaviors of objects. Being able to classify `SPlat::Asset`s through interfaces would be very helpful.

## Interface Segregation Principle

This is probably the least important consideration among the five, as recompilation is not such a big concern for the scope of our environment; it's not like a web service. However, it is true that I want to take advantage of interfaces such that `SPlat::Asset` and its subcomponents have independent developability further down the line.

## Dependency Inversion Principle

Even this early, `SPlat::Asset` is a little bit messy. My `SPlat::AssetFactory<T>` attempts to resolve this issue but doesn't do so in a meaningful way. Instead, I want to be sure that I take full advantage of an abstract factory class to cut down on dependencies. There are very limited cases where the actual concrete type is needed by a user, so instead, I want to make an `AbstractAssetFactory` class which does Asset CRUD (using non-volatile AssetProperties), and have separate implementations for each asset type that are controlled by `SPlat::Runtime`. This will ensure that my GOM is extensible down the line and hopefully make my architecture fit together a little more smoothly!

## Design

This contains a high-level redesign of my redesign for `SPlat::Model::Asset` and its constituents.

![asset redesign high-level UML](https://github.com/mwhicks-dev/SPlat/blob/main/uml/splat_asset_redesign.png?raw=true)

UML is TBD as there are a lot of classes now and I have deadlines to meet