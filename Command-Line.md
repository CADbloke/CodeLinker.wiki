###The Command Line...

`CODELINKER /?`   
`CODELINKER [Folder [/s]]`   
`CODELINKER [[Source.csproj] Destination.csproj]`   
`CODELINKER new [[Source.csproj] Destination Folder]`   
`CODELINKER new [[Source Folder] Destination Folder] [/s]`   
`CODELINKER strip [Destination Folder [/s]]`   
`CODELINKER strip [Destination.csproj]`   
`CODELINKER ... /noconfirm`   

```  
/?           This help text.

/noconfirm   Switch. Don't ask about overwrites etc. Use in batch jobs.

Folder   Links the source(s) into all CSPROJ files in the folder
         This is the destination folder that has Linked projects.
         The Destination projects need to have the source in their placeholder.

/s       Also iterates all subfolders. You just forgot this, right?
         use . for the current folder, add /s for all subfolders.

Source.csproj        optional Path to the CSPROJ with the source to be Linked.
                     if only 1 CSPROJ is specified then it is the Destination.
                     This source overrides all sources in the Destination.

Destination.csproj   Path to the existing Destination project.

new      Copies the Source to the Destination path and strips the contents.
         Creates new project file(s) with a placeholder + Source.
         For Folders it copies all Projects to the same destination Folder.

Source Solution Root  (optional)
         The root of the solution containing the projects to LinkCodez.
         Default is the current directory. Current? Depends - see the Wiki.

Destination Solution Folder.
         The Folder Name for the Linked project(s).
         If only one Folder is specifed then it is the destination folder.

strip    Creates Linked projects from ALL existing CSPROJ in the folder.
         /s iterates all subfolders . Strips out ALL code. Adds a placeholder.
         usage: manually copy an existing CSPROJ(s). Strip it. Add a Source.
         This is like "new" but doesn't copy anything.
         Fix References, build settings etc. Build it. Rejoice.
```

 - Wrap paths with spaces in double quotes.
 - Paths can (should!) be relative.
 - Source.csproj is optional,
   in which case you need to have the source project in the placeholder.
   So if you specify one CSPROJ file here it is the destination.

**The Destination CSPROJ file needs this XML comment placeholder...**

```xml
<!-- CodeLinker
Source: PathTo\NameOfProject.csproj     <== this is optional
Exclude: PathTo\FileToBeExcluded.cs     <== this is optional
Include: PathTo\FileToBeIncluded.cs     <== this is optional
-->

<!-- EndCodeLinker -->
````
 - `new` and `strip` creates this XML placeholder for you.
 - You may specify multiple `Source:` projects. No wildcards.
 - I don't check for duplicates of you have multiple `Source`.
 - If you don't specify a `Source` in the command call it better be in the destination `CSPROJ`.
 - You may specify multiple `Exclude`: &/or `Include:` items.
 - File name or path. Wildcards are OK.
 - `Exclude:` or `Include:` are a simple string wildcard match. `*` & `?` are ok.
 - `Exclude:` overrides Any `Include:`.
 - If you specify no `Include:` then everything is an `Include:`.
 - Each multiple `Source`: or `Exclude:` or `Include:` must be on separate lines.
 - Every run of CodeLinker will re-link the source CSPROJ into the space between the XML comment placeholders.
 - ALL code links inside these placeholders are refreshed every time. OK?