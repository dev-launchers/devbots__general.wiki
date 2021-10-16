# How to Contribute to DevBots

## Requirements:
Before you start contributing, you're going to need a few things:
- **Code Editor:**
    - We recommend [Visual Studio Code](https://code.visualstudio.com/) because of extensions and functionality with Unity.
      - Recommended Extensions:
      - Debugger for Unity
      - Unity Tools
      - Unity Code Snippets
    - Why? VS Code is familiar and tested by our team members, and is 100% guaranteed to support the useful functionality we appreciate.
- **Communication:**
    - While it may be obvious, you're going to need a GitHub account.
    - You're also going to need a Discord account, so you can:
        - Communicate effectively with other contributors
        - Test the changes you've made to the website
        - Receive help as you need it
    - Message `Quix (James)#9317` if you have any questions!

# Standards

## Code Style

### We use the [Code Conventions](https://docs.google.com/document/d/1-eUWZ0lWREFu5iH-ggofwnixDDQqalOoT4Yc0NpWR3k/edit#) from [Unity Open Project 1](https://github.com/UnityTechnologies/open-project-1)
Please take a quick look through them and refer back when questions occur!
<br>
<br>
## Commits, Branches, and Pull Requests
- Before starting anything, make sure you:
    - ```bash
      git checkout main
      git pull
      git checkout -b "branch-name"
      ```
    - This ensures that you are working on the newest copy of the project.
- Make sure your commit messages are descriptive, and in the present tense (per convention)
    - Example (using active voice)
    ```
      // Bad:
      I created a card component and added the rainbow as well as updated the image size

      // Good:
      Create card component
        - add rainbow bar
        - update image size
    ```
    - Your commit message should look like a list of instructions
- Create a new branch for each new feature you add.
- You can create a pull request (commonly referred to as "PR") by clicking a little notice when you visit the repository that includes "merge changes"
- Before creating a PR:
    - Create a page in **WIP 👷**
    - Check that your code passes [[our tests|Testing]]
    - Merge main into your branch and resolve any merge conflicts
    - ```bash
      git checkout main
      git pull
      git checkout "branch-name"
      git pull
      git merge main
      <You may need to resolve conflicts>
      git push
      ```
- When creating a PR:
    - Give a summary of all the changes you've made
    - Explain the purpose for any new structures or systems you've created
    - Make a note of any other affected scripts or functionality
    - An example from the [Dev Launchers Discord Bot Team](https://devlaunchers.org/projects/discord-bot) is at [#101](https://github.com/dev-launchers-sandbox/project__discord-bot/pull/101)
    - The destination branch should be **main**
- During a PR:
    - You may be asked questions about what certain things do
    - You may be asked to refactor/change your code because:
        - It doesn't comply with the standards we've set forth
        - It would be wise to add a new feature
        - Or, something is missing or confusing

## [ADVANCED] Reviewing Pull Requests
- Once you're feeling confident on the project, you can help keep our main branch up the date with the latest additions.
- **[Required reading if you're new to merging](https://git-scm.com/docs/git-merge)**
    - Reviewing other Devs' code can be a great way to improve your skills, and your generosity is invaluable to the project
    - To review and approve a PR, first click into the PR on GitHub
      - Read the PR comments to familiarize yourself with the intended changes
      - Check out "Files changed" and make sure nothing is breaking code conventions or has other errors
    - Then, test their code out: switch to their branch and merge in main (This is purely local)
    - ```bash
      git checkout main
      git pull
      git checkout "branch-name"
      git pull
      git merge main
      ```
    - At this stage you _**DO NOT!**_ want to commit or push, you're simply testing the merge locally.
    - Next, you'll need to sort out any merge conflicts. These can be handled through VS Code.
       - If the conflicts are trivial, such as the branch missing minor changes, simply make a choice in VS Code and push the new changes to the branch.
       - If the conflicts are complex, ask the feature creator what their intention is, and use your best judgement or ask in Discord if they're unsure.
       - Now, test the feature out! Make sure the game runs and passes our [[tests|testing]]. 
       - If everything looks good, push the any changes and submit an approval on GitHub. You can now merge the branch.
    - (And remember, a local hard reset can save you in a pinch.)
    - ```bash
      git fetch origin
      git reset --hard origin/main
      ```
*Template credit: [Enjoy2Live](https://github.com/Enjoy2Live)*
