New to GitHub and contributing to Codewind? No worries! Get started here to start contributing to Eclipse repos, create a pull request, and more.

# Setting up your Eclipse account
1. Create an Eclipse account. Verify your account after you receive the verification email.
2. Sign the Eclipse Contributor Agreement (ECA).
3. Associate your Eclipse profile with your GitHub ID.
For more information on how to set up your Eclipse account, see the Codewind GitHub Workflows wiki at https://wiki.eclipse.org/Codewind_GitHub_Workflows.

# Creating a pull request
## Prerequisites
1. Select your editor.
   - A. Use Eclipse, VS Code, the command line, or a combination of these tools to create a pull request. Unless you're an Eclipse committer, your commit needs to include a signoff statement, which you can't add with GitHub Desktop or the GitHub web browser.
   - B. These instructions show how to use the command line to work with GitHub and VS Code to edit a file.
2. If you don't already have access to Git commands with your Terminal, set it up by completing these instructions: https://help.github.com/en/articles/creating-a-personal-access-token-for-the-command-line.
3. Clone the repo that contains the files you want to edit.
   - A. Go to the **Code** tab of the repo and click **Clone or download**.
   - B. Copy the text in the **Clone with SSH** text box.
     - If you currently don't have any SSH keys on your machine and associated with your GitHub account, go to the "Adding an SSH key" section.
   - C. Go back to your command line and go to the folder in which you want to clone the repo.
   - D. Enter the command `git clone <name of repo>`. In place of `<name of repo>`, paste the text from the **Clone with SSH** text box.
4. Create a fork.
   - A. Go to the repo that you want to create a copy of. Click **Fork**.
   - B. When prompted to choose a location for the fork, click your account.

# Adding an SSH key: Modifying the `~/.ssh/config` file
1. Follow the steps from this link: [Generating a New SSH Key and Adding it to SSH Agent](https://help.github.com/en/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent).
2. Follow these steps to modify your `~/.ssh/config` file to automatically load keys:
   - A. Open your command line.
   - B. Enter the `vi ~/.ssh/config` command.
   - C. Enter the following commands:
        ```
        Host*
        AddKeysToAgent yes
        UseKeychain yes
        IdentityFile ~/.ssh/id_rsa
        ```
    - D. Enter the `ssh-add -K ~/.ssh/id_rsa` command.
    - E. Enter the `cat ~/.ssh/id_rsa.pub` command. A link appears.
    - F. Go to the **profile** on your GitHub account.
    - G. Select **settings**.
    - H. Select **SSH and GPG keys** from the **Personal settings** table.
    - I. Select **New SSH Key.**
    - J. Name your SSH Key. Example: `your name-Mac`
    - K. Copy the link from your command line and paste it in the SSH Key box. You now have the SSH Key to use.

# Setting up your triangle workflow
- You now have three repositories for the same content:
   - Remote (master): The main repo that exists on the web as part of the Eclipse project.
   - Local: The cloned repo that resides on your local machine.
   - Your fork.
- Now, set up a triangle workflow to keep these three repositories in sync with each other.
1. From the command line, `cd` into the repo folder.
2. Rename your `origin` to `upstream` with `git remote rename origin upstream`.
   - The command breaks down like this: `git remote rename <current name of repo> <new name of repo>`.
3. Add your fork:
   - A. Go to your fork on the GitHub web browser and click **Clone or download**.
   - B. Copy the text in the **Clone with SSH** text box.
   - C. Go back to the command line and enter `git remote add myfork git@github.com:<user>/<project>.git`, replacing `git@github.com:<user>/<project>.git`with the content that you copied from the `Clone with SSH` text box.
     - Example: `git remote add myfork git@github.com:samplename/codewind-docs.git`
4. Check the names of your fork and your cloned repo by entering the `git remote -v` command.
   - Your fork is `myfork`.
   - The cloned repo that exists on your local machine is `upstream`.
     Example:
     ```
     myfork        git@github.com:samplename/codewind-docs.git (fetch)
     myfork        git@github.com:samplename/codewind-docs.git (push)
     upstream        git@github.com:samplename/codewind-docs.git (fetch)
     upstream        git@github.com:samplename/codewind-docs.git (push)
     ```
5. Enter the following commands to connect the three copies of the repo:
   ```
   git config remote.pushdefault myfork
   git config push.default current
   ```