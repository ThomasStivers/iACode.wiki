# What Is Version Control?
As we write software it is common to have many files of source code in various states of stability. There is the version ready to be used by end users, the one for beta testers, the one you are working on at the moment, and the one you worked on last Tuesday when you had that great idea that kind of worked, but you didn't get around to finishing.

Version control systems, revision control systems, or any number of other names describe a system where you can check in your work when it is at a known state and then come back to that state with ease. You might think of it as a way to save your game. [Git](https://git-scm.com/) is one of the most widely used revision control systems in 2017. There have been many other systems, and many of them are still used by major open source projects, but git allows developers to collaborate easily without getting in each others' way.

## Installing Git
Github provides a suite of tools called [Github Desktop](https://desktop.github.com/) which include the git command line tool, but when getting started the Github Desktop client may seem overwhelming. Github Desktop is accessible, but the application window behaves more like a web page than a standard Windows application. You will have to switch between the virtual cursor/browse mode and forms mode/focus mode quite a bit in this app. For JAWS `Insert+Z` and for NVDA `Insert+Space are your friends. Happily for me you can get to a command line environment from within the Github Desktop with `Control+grave accent`. There are plenty of keyboard shortcuts in Github Desktop and it is easy to make commits with both summary and description log messages.

## Example
This wiki is hosted on [Github](https://github.com) and can be updated by its owner. If you have git installed you can make a copy of the wiki for yourself using the [`git clone`](https://git-scm.com/docs/git-clone) command as follows:

	git clone https://github.com/ThomasStivers/iACode.wiki.git

The above command makes a copy of this wiki in a directory on your computer. Now you can edit the markdown source code of the pages to your heart's content. If you make a change to one of the files you can save it back to the repository on Github as follows:

	git add updated-file.md
	git commit -m "Updated a file."
	git push

Now your changes have been recorded and the version of the file at Github is updated.

## Some Projects Using Git
Thousands of open source projects use git to collaborate. Here are just a few examples.

 - [NonVisual Desktop Access (NVDA)](https://github.com/nvaccess/nvda)
 - [Notepad++](https://github.com/notepad-plus-plus/notepad-plus-plus)