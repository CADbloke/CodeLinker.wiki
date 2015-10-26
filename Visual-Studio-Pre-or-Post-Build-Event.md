If the CodeLinker EXE was copied to the Solution's root folder the post-build events would look like this ...
```
$(SolutionDir)CodeLinker.exe \_Builds\CodeLinker-3.5\CodeLinker-3.5.csproj
$(SolutionDir)CodeLinker.exe \CodeLinkerGui\CodeLinkerGui.csproj
$(SolutionDir)CodeLinker.exe \_Builds\CodeLinker-3.5\CodeLinkerGui-3.5.cspro
```

They are only like below because this project is so ridiculously self-referential...
```
$(TargetPath) ..\..\..\_Builds\CodeLinker-3.5\CodeLinker-3.5.csproj
$(TargetPath)  ..\..\..\CodeLinkerGui\CodeLinkerGui.csproj
$(TargetPath)  ..\..\..\_Builds\CodeLinker-3.5\CodeLinkerGui-3.5.csproj
```
In each case of the above the destination project contains the `source:` etc information to Link code into itself.