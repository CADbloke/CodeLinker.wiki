##Why Even Is This?
I ([CADbloke](https://CADbloke.com/)) write AutoCAD plugins, amongst other things. They also need to run in IntelliCAD, NanoCAD, BricsCAD, Graebert ARES, WalmartCAD or whatever else pops up, as well as a lot of versions of AutoCAD dating back to 2007 as well as AutoCAD OEM and RealDwg. Don't forget Teigha. The build settings, .NET framework version, x86/64 and project references are quite different between the platforms but they can (generally) share most of source code. *Write once, build many*.   

I tried other approaches but they were [horribly](http://www.theswamp.org/index.php?topic=41868.msg497509#msg497509 "HORRIBLY") [complicated](http://www.theswamp.org/index.php?topic=49039.msg541752#msg541752 "COMPLICATED") and Nuget broke most of them. Ok, I broke them with Nuget. An online colleague came up with a [better solution](https://sites.google.com/site/aroundcad/home/autocad-net-templates) but it still wasn't simple enough for me. This Solution (see what I did there?) means you can separate the build and code concerns. I also like being able to step through the debugger and see what the code is doing in a specific build. I also like to see what `#if~ compiler directives do to my code. This ill never be simple but I wanted something that wasn't a rocket science in itself.   

Here are the requirements straight from my Trello board before I wrote this ...  
###Code Linker Requirements
 - One project that manages the common Source Code. This is necessary because files are included in different ways, eg. `XAML.CS` files depend on their `XAML` file etc. This needs to be managed in one place - **one version of the truth** and it needs to be managed by a `csproj` file. 
 - The canonical project actually builds and is the primary development project, usually the current version of AutoCAD. It is where you will spend most of your time. The destination projects are for build configs and tweakage to make it work for the target platform
 - Adding a build config and debugging should be as easy as adding another project to the build collection with minimal preparation. It should know all about the common Source Code. It could have its own code too that overrides the canonical source with specific code for this build
 - The primary development project knows nothing of any recycles of it and is not affected by them. ever.
 - Source Code should be displayed in the build project. All `#If` compiler directives should work. Debugging should step through the code
 - Source code should be synced between projects without user intervention, automatically so it is not overlooked.
 - Easy to maintain. If you accidentally add the code to the wrong place, just move it to the right place and it all heals itself.
 - Unloading Build projects should not affect anything - they should still update and all that. Nothing should break.
 - Keep all the Build projects in a separate folder out of the way to avoid clutter.
 - Build projects should also be able to have code that compiles as well as the canonical code. This is for `Overrides` etc. 
 - it should easily bolt on top of something that already exists with minimal carnage.
 - Shared Projects don't have the source code right in front of you, don't do 3rd party libraries and their intellisense etc.. ok, if they do then I got it wrong. Tell me how.

