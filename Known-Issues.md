##Project References
When you create a new project using the GUI it keeps all the old references from the source project. You may need to change them if you are changing the platform, 3rd party libraries etc.

If / when you add or change a reference in the original source project then it may have knock-on effects in any project that links back to it - you may have to update the references in those projects too. 

Nothing about Project references is managed by Code Linker, that it outside the scope of this app.

##Nuget packages
This is the same case as for References but is possibly more complicated (or not, as of writing I haven't had much Nuget action in this context). Having said that, any packages you add / remove / update should be managed properly by Nuget and they should get the correct versions. That's what Nuget does, right?