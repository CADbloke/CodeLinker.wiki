I encourage you to mess around with a clone of this project, it uses itself in a few different ways so it is a good example of itself. Try renaming a few things, adding new projects etc and see what happens. I promise you nobody will die.

###[Current Issues](https://github.com/CADbloke/CodeLinker/issues)
Check the current Issue tracker queue, I'm not going to duplicate that here.

###Project References
When you create a new project using the GUI it keeps all the old references from the source project. You may need to change them if you are changing the platform, 3rd party libraries etc.

If / when you add or change a reference in the original source project then it may have knock-on effects in any project that links back to it - you may have to update the references in those projects too. 

Nothing about Project references is managed by Code Linker, that it outside the scope of this app.

###Nuget packages
This is the same case as for References but is possibly more complicated (or not, as of writing I haven't had much Nuget action in this context). Having said that, any packages you add / remove / update should be managed properly by Nuget and they should get the correct versions. That's what Nuget does, right?

###Refactoring / Renaming files
Refactoring may get tricky at times. I found that often I had to rebuild the solution so Visual Studio & Resharper could catch up to what is going on before I could do some name change refactors. If you rename a file in the source project then you will notice all the destination projects break because they have a link that is suddenly invalid. Rebuild the source and [run CodeLinker on it again](https://github.com/CADbloke/CodeLinker/wiki/Visual-Studio-Pre-or-Post-Build-Event) to refresh the links.