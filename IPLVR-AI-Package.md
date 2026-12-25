As of commit [fa1f538](https://github.com/IMTEL/The-Candidate/commit/89aae045b67ae4386e3fe457b4037dfd487d5f84) the AI tools have been moved over to a separate package allowing multiple application to take in use of them.

Until this part gets moved over to its own repo, you should be able to access it by adding [this link](https://github.com/IMTEL/The-Candidate?path=/The-Candidate/Packages/no.ntnu.iplvr.ai.tools), to the unity package manager (still untested). The package is depended upon the Unity Interference Engine for running local models and Alchemy to shorthand some of the Editor functionality.

The following package has the following providers implemented:
- Ragdoll (Function call, LLM)
- OpenAI (LLM)
- ElevenLabs (TTS)
- Local Espeak (TTS)

NB: For the local Espeak model to work, you will need to grab the compiled version found in [this](https://github.com/IMTEL/The-Candidate/tree/main/Assets/Plugins) folder and place it at the same area.

## Providers
Providers are treated as assets to allow the functionality to allow multiple different types to be referenced and configured, how the developer chooses to categorize them are up to themselves.

These asset providers are normally wrappers around a service implementing either the ITTService or the ILLMService (a multi one does not exist at present day, but is one of many ideas that can be implemented). 

The core functionality of the providers are just to allow a configuration setup towards the service, with common elements. These are mostly either API keys, urls or models that they have access to. Some properties will trigger a refresh for fetching the models again, allowing the options or properties to be updated. 

To create a provider you can simply right click in Unity Project Browser -> Create -> Services and then the correct service you are after.

## Agents
Agents are the core feature used in this tool package as it allows the customization and calling of agents. Agents are depended upon a provider asset object that has been already configured with the correct setup towards the provider. Agents can be setup up with both a LLM and TTS asset, which can be configured using the options provided in the provider.

Depending on the service you either will be using:
```C#
public Task<LLMResponse> CallLLM(IEnumerable<LLMDialogue> dialogs)

///                         or

public IAsyncEnumerator<AudioClip> CallTTS(string dialog)
```

In addition, the Agents are setup with their own custom inspector allowing you to drag such properties in and configuring them based upon their option properties. While a name for the agent is optional, it is needed if the function call has been whitelisted

### Function calls
To allow for function calling the package allows you to describe functions as using tags within your application. The agent will be needed to be in the class that has these functions.

As of writing it 23.12.2026, the following tags exists:
- LLMTool, which you would need to describing when the function is supposed to be called and can be whitelisted to only allow a certain number of AI agents to access the tool.
- LLMParameter, which you describe what you expect the value is supposed to represents. You do **not** need to mention the typing as this will be added within the prompt

A example can be found int the [dialogue system](https://github.com/IMTEL/The-Candidate/blob/main/Assets/Scripts/Systems/DialogueSystem.cs) with the following lines:
```C#
    [LLMTool("Creates a new dialogue for a specific NPC", agentRole = new string[] { "Coordinator" })]
    public async Task CreateDialogue(
        [LLMParameter("The NPC that is gonna talk")] string NPC,
        [LLMParameter("The context behind the dialogue")] string Context,
        [LLMParameter("What they are supposed to say in the dialogue")] string Direction)
    {...}
```

NB: Ragdoll does not support us to send functions directly. Therefore, the functions need to be configured into ragdoll with the same name and parameters

The functionality has not been fully extended to allow all types of classes, but the fundamental as float, int, bool and string are. Further implementation of types can be added within the class LLMToolParameter, that handles the conversion and permission of such attributes.

We do not recommend allowing the LLM to write its own code and executing it within the program as that might be introducing bugs, and unintended behavior. If you do intended to do it trough a string, do it at your own risk.

## Options
Options within this package is a class that can match by name and type, but does not check for the value. This is for 2 reasons:
1. Value is irrelevant for a option as these are constantly changed by the user
2. Simplify the lookup time for a option

The reasoning for their implementation is that Unity does not have a good system to allow a flexible option design, without adding a inspector for each different asset. Instead, they are used to be storing the attributes instead by allowing them to be a little more flexible (in addition to giving a headache with unity's serialization system).

When developing a new option it is important to both hashcode and equals gets overwritten to not include the values when checking or calculating. This would allow more versions of the same option to show up within the set and/or other pieces of code that compares and looks up the correct typing.

### OptionSet
In addition to options, there is also a OptionSet built in within the package, to allow faster fetching of the option trough type and name.

These are mostly a storage device for the different kinds of options, but are flexible with fetching and combining different sets together. 

## Common Troubleshooting
A list of common troubleshooting will grow here as part of the package growing or be setup:

- **The inspector does not show up and errors in console with a null reference**: This is most likely do to a change within the provider where unity does not know where to find the property anymore. Either recreate the asset or try running the properties again to update the object.