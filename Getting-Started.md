Let's get started! Follow the steps below to learn how to fork the repo, give it a name, and start coding.

# Step 1: Forking/copying the repo template
On this repo, forking one-click process. Simply press **Use this template** to make a copy of the entire repository.

You'll then be asked where you want to fork the repo:
* Choose your username if you are forking this repo to practice coding
* Choose @EmuxApp if the project is official

Continue along the steps, entering the name of your project (without spaces) when asked for the repo name.

# Step 2: Writing a description
To ensure that it's easy to understand about your project is about, edit README.md by pressing the ✏️ icon.

Change it to say the following (of course replacing 'Project Name' etc.):
```markdown
# Project Name
The project description goes here.
```

You can also add some other information about your project if you wish.

Next, ensure that your changes are committed and then press the ⚙️ icon next to **About**. Write the same description as what's written in README.md.

# Step 3: Cloning the repo
I assume that you know how to clone the repo onto your own computer. If you don't, then [learn more on the GitHub Docs](https://docs.github.com/en/github/creating-cloning-and-archiving-repositories/cloning-a-repository). I suggest that you download [GitHub Desktop](https://desktop.github.com/) if you're more UI-oriented.

Ensure that the repo is cloned into a location on your computer of your choosing.

# Step 4: Opening the repo in Visual Studio Code
Emux uses [Visual Studio Code](https://code.visualstudio.com/) as its favoured IDE. Launch Visual Studio Code and then press **File** > **Open Folder...*. Choose the folder that was automatically created when you cloned the repo.

The template repo is marked with loads of references to `{APPNAME}` which you must replace with your platform's name. To replace all of those references at once, press the 🔎 icon in the sidebar. Type in `{APPNAME}` into the **Search** input, and then type in the name of your platform into the **Replace** input.

![Screenshot of Search tool in Visual Studio Code](https://i.ibb.co/5XZhFgC/image.png)

Then press the button to the right of the **Replace** input (next to **AB**) to perform the global replacement in the repo. You should now see your platform's name in the code!

# Step 5: Starting a server
Run server.py in the repo to start a local web server. You can then visit http://127.0.0.1:5000 in your web browser to run and test out your app! 🎉

Refresh the page whenever you've made changes to the code to reload your app. If your web browser is caching content (meaning that old changes are still applying), holding Ctrl, Shift or Cmd (on macOS) and clicking the refresh button often works.

# Step 6: Coding your app
Refer to the `TODO:` comments to learn what you should do next. There's plenty of them in index.html, but some also are in style.css.

It is recommended for you to install [TODO Highlight](https://marketplace.visualstudio.com/items?itemName=wayou.vscode-todo-highlight) in VSCode to make finding TODOs easier!

Refer to the [Code Reference](https://github.com/EmuxApp/EmuxUITemplate/wiki/Code-Reference) page to learn more about the functions of Emux UI.

## Committing your changes
Click the branch icon in the sidebar of VSCode to make a commit. You'll be prompted to enter a short commit message which summarises the changes that you've made. A list of files that have changed since the last commit will appear below the message input. If no files 
appear, click 🔄. Otherwise, once you've written your message, click ✔️.

![Screenshot of Source Control tool in Visual Studio Code](https://i.ibb.co/tczBN9t/image.png)

Finally, sync/push your changes by clicking the 🔄 in the bottom-left corner of your screen, next to the small branch icon. This will sync your changes.

![Screenshot of Sync button in Visual Studio Code](https://i.ibb.co/sRKwp2Q/image.png)

## Pulling changes that others have made
If somebody else has made a few changes and you want to look at them, click the 🔄 button again to pull those changes. Note that you don't have to always do this if somebody else has made a change ─ changes between two or more differing copies of the same codebase will be automatically merged.

## Recommended: branches
It is good practice to use branches. [Learn more on one of GitHub's guides.](https://guides.github.com/introduction/flow/) Branches allow for multiple versions of the same codebase to coexist on GitHub, and they can be merged through [pull requests](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-requests). That way, we can ensure that all code is of good quality through code review, and so multiple people can work on implementing different features at once.

**That's it!** Phew. 😅