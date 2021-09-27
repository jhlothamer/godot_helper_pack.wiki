The SoundTrackMgr and SceneSoundTrack nodes work together to allow you to setup soundtracks to play automatically for the scenes in your game.

To use these nodes:

1. Create a new scene with a SoundTrackMgr node as the root and save it.
2. Add a SceneSoundTrack node as a child to the SoundTrackMgr.
3. Increase the size of the Scenes property array for the SceneSoundTrack node.
4. Click the folder icon on the entry and select the scene file that the soundtrack will play for.
5. Add the AudioStreamPlayer, AudioStreamPlayer2D or AudioStreamPlayer3D nodes as children to the SceneSoundTrack node and set it's stream.
6. You can add more than one stream player per SceneSoundTrack node.
7. You can specify more than one scene per SceneSoundTrack.  Sound streams will play un-interrupted when switching between any scenes in the Scenes array.
8. Lastly, add the new scene (created in step 1) underthe AutoLoad tab in Project Settings.

The SceneSoundTrack node has one property not discussed so far.  It's called Startup.  If checked the audio streams will automatically play when the game starts.  In this case no scene needs to be added to the Scenes array.

For those who are more visual your SoundTrackMgr scene node tree will look like the following.

* SoundTrackMgr
* * TitleSceneSoundTrack  (Note: don't forget to set the Scenes array or check Startup)
* * * TitleMusicAudioStreamPlayer
* * CreditsSceneSoundTrack  (Note: don't forget to set the Scenes array or check Startup)
* * * CreditsMusicAudioStreamPlayer
* * LevelSceneSoundTrack  (Note: don't forget to set the Scenes array or check Startup)
* * * LevelMusicAudioStreamPlayer



