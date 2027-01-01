# FasterPlayablesGD

FasterPlayablesGD is a custom solution, inspired by Unreal Engine's CharacterMovementComponent

UE's CMC is known for being fast - compiled in C++ and uses logarithmically reducing movements to decrease the possibilities of clipping inside geometry. 
In the same way we use that same logarithmically reducing, in addition we create multiple states akin to popular movement shooters might have. 

the following is similar to Unreal Engine's CMC: 
- Input handling
- Acceleration handling
- Custom Input Flag Handling

Not yet implemented: 
- Client Prediction
- Server Authorization
- Networking In general

## Movement Features 

### Walking
the CMC from Unreal Engine actually handles running as a sort of substate of the walking state. We do the same here. 

### Sliding
Using the crouch input from out input flag and above a speed threshold we'll slide. This state handles sliding down slopes and also landing on slopes. 
We also added a bounce off the first fractions of starting the slide. 

Sliding also increases gravity and increases acceleration control by actively changing the velocity towards the player's intended directions. 

### Falling
Uses somewhat similar system to Unreal Engine but not quite implemented properly. I'll have to read a little more from the source to understand how they really handle mid-air movement. 

### Wallrunning
while next to a wall we'll stick to it and ride alongside it. It holds the same rules as Respawns Titanfall and similar movement to it as well. 

## Next 

I'm hoping to move with to work alongside [Limbo Ai](https://github.com/limbonaut/limboai)'s State Machine as it would be a good extension and would allow for users to make their own states. 

# Installation

1. In `GitHub releases <https://github.com/amanouttofallasleep-prog/FasterPlayablesGD/tags>`_, download the latest pre-compiled release build for your platform.
2. Download the demo project archive from the same release.
3. Extract the pre-compiled editor and the demo project files.
4. Launch the pre-compiled editor binary, import and open the demo project.
5. Run the project.
