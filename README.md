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

### Next 

I'm hoping to move with to work alongside [Limbo Ai](https://github.com/limbonaut/limboai)'s State Machine as it would be a good extension and would allow for users to make their own states. 

## Installation

1. In Github Releases, download the latest pre-compiled release build for your platform.
2. Download the demo project archive from the same release.
3. Extract the pre-compiled editor and the demo project files.
4. Launch the pre-compiled editor binary, import and open the demo project.
5. Run the project.

## Usage

Create a scene with the new node: Playables as it's root
Define the collision and camera as you would need to inside the scene for the player 
Attach the camera and collision

Inside either your _process() or _physics_process() 
<img width="1300" height="372" alt="image" src="https://github.com/user-attachments/assets/65ea0481-da4b-44bc-811f-0442817b0533" />

You can set up the movement and the inputs like so. PhysTick(), delta defines the change in time, and int defines the current amount of iterations. 

We use set input direction for our acceleration akin to Unreal Engine. 
Crouching, Jumping, and Sprinting are handled as well. 

The CMC uses input flags so that later we can use it for client prediction in networked games. Sending inputs as simple byte flags 
we have one byte flag can be used for 8 inputs. 

We also hold a charge flag with jump and dash. In my Game we actually have to charge both the jump and the dash separately. So we serialize the first 4 bits as dash and the second 4 bits as a jump charge.
Under a tested environment in UE4 and UE5 its seen some success, so I've implemented it here as well, maybe later implementing networking will see some better use. 



