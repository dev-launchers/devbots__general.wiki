# HOW TO USE AUDIO SCRIPTS

### **MUSIC**
1. Create a music scriptable object in the prefabs folder under
scriptable object>>Music

2. Add this object under the array of scriptable music objects under the audio manager

3. To call from code, call the function, pass the name of the music as a string


***


### **REACTIONARY SOUNDS**
> (UI clicks, Ca-ching sound, fanfares, sound effects)

1. Create a reaction sound in the prefabs folder under
scriptable object>>Reactionary

2. Add the SoundProducer script onto the object making the sound

Add the required object in the object slot in the script

If you want to create the sound through a UI element:
	Call the function PlaySound() from the **event system**

If you want to create the sound from the script:
	Call the function PlaySound() 

***


### **BOT PART SOUNDS**
> For any sounds belonging to something that is a part of a bot

Every bot has a BotAudioManager with the audio source.
Every bot part prefab has a BotPartAudio script and the BotPart base script has a reference to this script on the object.
Every bot part **can hold multiple sounds**. 


1. Create a Part Sound prefabs folder under
scriptable object>>Bot Part Sound

2. Add the BotPartAudio script to the BotPart prefab

3. Add the required sound object in the object slot in the BotPartAudio script

4. Set a name for each sound in the object array

To call, one must use _botPartAudio.PlaySound(string sound_you_want_to_play);_ to play the sound. 
You **do not need to put an argument** if there is only one sound.

The sound is to be loaded as a serialized object of type PartScriptableObject onto the BotPartAudio script.

Every sound scriptable object **must be named with a string**.

This object will hold the **pitch** and **audio clip**.