The Natural Grounding Player is a revolution of the entertainment industry. It allows us to use media for empowerment and transformation instead of for diversion. It has the potential to create a whole new ecosystem. The amount of Natural Grounding resources is booming since the past few years, especially from Korea and Japan.

Yet, this is only the beginning. There is a lot more that needs to be done. If you would like to contribute to this project, here is what needs to be done.

## Improvements to the download manager

The download manager has to support downloading from other sources, such as Video, Facebook, or self-hosted. If the download fails, perhaps we could suggest the user to try downloading it with http://www.clipconverter.cc/

Also, there needs to be support for download audios and images, including extracting audios from YouTube.

## Adding SuperRes to the Media Encoder

madVR implemented SuperRes which does a GREAT job at enhancing the quality of videos. If this could be added to the Media Encoder, I believe it would give a considerably better output. However, SuperRes isn't currently supported in AviSynth. It is a shader, and <a href="http://forum.doom9.org/showthread.php?p=1725774#post1725774">there is an old AviShader code that allows running shaders with AviSynth</a>. If someone updates that code, perhaps it would be possible to run SuperRes. <a href="http://forum.doom9.org/showthread.php?t=172138">This thread discusses SuperRes and AviSynth.</a>

## Porting to Linux and MacOS

The software is written in C# which can run on Linux and MacOS with the MONO Framework. The database, SQLite, also work on Linux and MacOS. The only thing that would need to be rewritten is the graphical interface as WPF doesn't run on MONO. Also, there is business logic code that is currently within the UI layer. While programming a new interface, all non-UI logic code would need to be moved out of the UI layer, and there should be a clean separation between the business logic and the UI. The media player also needs to be replaced with something else. All video enhancement features such as SVP, madVR and the Media Encoder cannot be ported.

## Porting to mobile device

The UI can also be rewritten for mobile devices with Xamarin, who can provide a free license for Open Source projects like this one. Again, all the logic of the software should remain the same while several graphical interfaces can be programmed on top of it.
http://resources.xamarin.com/open-source-contributor.html

## Central Website and Database Synchronization

This really will be the biggest piece. A central server must be added to host the database of resources so that anyone can contribute and add resources, as well as download all newest available resources. There are lots of features that could go in here. This is what will allow users to have their own databases and to share their resources with each other to build a collaborative environment. For energy readings, so far, I'm the only one who can do it, but users can suggest their own modifications that must be reviewed.

Another UI for the player should be built online, which would work on Chromebooks and any web browsers. However, this would have more limited features as they won't be able to add their own purchased VCDs and DVDs to their playlists.