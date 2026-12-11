Most of the components within core can be found within the Bootstrap prefab.

The core system are as follows:
- DialogueScheduler
- DialogueSystemComponent
- Extended Whisper Manager
- SpawnManager

## Extended Whisper Manager
Extended Whisper Manager takes the use the Whisper Manager and microphone recorder by Macoron, with some additional functionality. The manager is used to start, stop and notify other components on changes to the microphone. In addition, when the transcript is finished, it will send the dialogue to the components subscribed to the components

## DialogueScheduler
Dialoguescheduler is a script designed to queue NPC dialogs. It takes in a set tuple of a NPC and dialog will be added to a queue and run trough the different dialogues with each NPC.

## Dialogue System Component
Most of the brain worked is in the dialogue system component,  

TODO: Finish up the text
