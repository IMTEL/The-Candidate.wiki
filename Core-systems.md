Most of the components within core can be found within the Bootstrap prefab.

The core system are as follows:
- Extended Whisper Manager
- DialogueSystemComponent
- DialogueScheduler
- SpawnManager

## Extended Whisper Manager
Extended Whisper Manager takes the use the Whisper Manager and microphone recorder by Macoron, with some additional functionality. The manager is used to start, stop and notify other components on changes to the microphone. In addition, when the transcript is finished, it will send the dialogue to the components subscribed to it.

One of this includes the DialogueSystem

## Dialogue System Component
The dialogue system is mostly composed of 2 agents with each their roles:
- The Coordinator, a agent setup in ragdoll to choose what NPC's are allowed to speak after the user have talked. 
- The AD summarization (Not implemented due to domain confusion with another project in autumn 

The following flow happens when a user dialogue gets given:
1. A dialogue gets sent in and a cancellation token gets given back
2. A list of the NPC's gets sent with the prompt to the coordinator
3. The coordinator sends a list of functions calls with the NPC that is gonna talk, the context and the direction on the dialogue.
4. The functions gets called, and gets gate kept only allowing a new dialogue creation when another is under creation.
5. After a dialogue is created, the dialogue are sent to the Dialogue Scheduler which takes it further and controls the playback of the dialogue.

## DialogueScheduler
Dialoguescheduler is a script designed to queue NPC dialogs. It takes in a set tuple of a NPC and dialog and adds them to a queue. It uses the listener pattern to link it up with both the pause and the extended whisper manager to allow for stops in the dialogue in case of a pause or clearing the queue if the user speaks again.


## SpawnManager
For spawning of the NPC's, the system uses a spawn manager which stores a set of NPC prefabs they can spawn.
These NPC's will be randomly picked up to the amount of actors specified by the user in the start scene.


