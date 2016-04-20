The reason for this toolset being on Github is to allow the community some say on what should be included.

##Issues
Issues are a great way to get in contact with the developers who are directly contributing to the toolset. They don't necessarily need to be _issues_ per se. As a general guideline, we would like to see the following information when posting (if relevant):

1. Houdini Version
2. Operating System
3. Overview (high-level description of the tool/bug/request)
4. Detailed description (steps to reproduce bug, how the new tool works, how _should_ a tool work, etc)
5. Example files (please submit if possible!)

Feel free to post any of the following:

* Bugs
If there's an issue with a current tool, definitely make a post! Just be sure to describe the issue as clearly as possible and with all steps required to recreate. It particularly helps to have a `.hip` file attached. Just remember to strip anything that your company would consider a breach of contract!

* Feature Requests
If there's a missing feature or something you would like to see made, make a post about it! For this, describe the tool you would like to see in full detail. Generally, that should include an overview of what the tool does, and then a description of the workflow. Text is fine, but if you can find a sample video, that would work great!

* Pull Requests
Got a tool made? Made a major fix to one of the current tools? Make a pull request! This assumes you forked the repository, are working in one of the branches aside from the main Houdini branch, and the tool is complete. Please overview the changes or the new tool and describe the updated/new workflow.

* Tool Discussions
Something seems confusing to use? It's not quite a bug, but the workflow is so maddening that you need to mention it? Tool discussions are also welcome! Topics could include workflows, user experiences, user interfaces, help documentation adjustments, etc.

* The Repository
I suppose this pertains more to the wiki than anything else. If there needs to be adjustments to the wiki for any reason (example: a set of instructions isn't clear or is missing), be sure to let us know!

##Pull Requests
I mentioned pull requests above. This is a way for the community to copy the repository, make adjustments or add tools, then submit the changes for us and the community to review. Generally, the workflow for a single tool goes like this:

1. Fork the repository to your own Github repository
2. Pull the main Houdini15.0 branch into your own custom branch
3. Make adjustments to current tools or add your own tools
4. Make sure there's some documentation!
5. Once complete, make sure any unnecessary files are cleaned
6. When the project looks like it's 100%, make a pull request into the appropriate branch using the issue guidelines above! (do not submit directly to the main Houdini branch **UNLESS** it's an important hotfix)

From there, we and the community will review the pull request to see if the tool is really necessary, follows coding guidelines, needs adjustments, etc. If all looks well, then it will be merged with the indicated branch! If a feature branch needs to be made, be sure to indicate so in the pull request or in an issue. From there, it'll either be tested in that branch, or merged into a Houdini[##-#] - Beta branch or something along those lines. After giving it some time to be tested, it'll be moved into the main Houdini branch!