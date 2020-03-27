To update the Codewind website, push the content to the [repo](https://git.eclipse.org/c/www.eclipse.org/codewind.git/) where Eclipse hosts the website.

# Obtaining credentials
1. Be an Eclipse project committer.
2. Add the ssh-rsa key so that you won't be blocked from pushing the site to make it live:
   - A. Log in to `https://git.eclipse.org/r/#/q/status:open`.
   - B. Click your user icon and click **Settings**.
   - C. In **Settings**, click **SSH Public Keys**.
   - D. Now, navigate to the Terminal on your computer. Enter `~/.ssh`.
   - E. Enter `ls` to view the contents of the file. You should see `id_rsa.pub`.
   - F. Enter `cat id_rsa.pub` to display the ssh-rsa key.
   - G. Copy the key, starting from `ssh-rsa` at the beginning all the way to your email address at the end.
   - H. Back on the `https://git.eclipse.org/r/#/q/status:open` website, return to the **SSH Public Keys** section of "Settings." Paste the ssh-rsa key into the key box. Add the key.

# Preparing for a release
**Note:** To preview the release branch, follow only steps 1 through 6. If you anticipate more changes to the release branch before the release, you should be able to delete the branch you created for your preview and then create a new branch after all changes for the release are merged.
1. Open an issue for release preparation of the docs.
2. In your Terminal, go to the `codewind-docs` `master` branch. Run `git fetch upstream`. This command pulls in everything from your remote repository to your local repositories.
3. Then, run `git log` and make sure that you see your latest changes.
   - To exit out of `git log`, enter `^q`.
4. Create a branch for the release, such as 0.4.0.
   - It's best to create a branch shortly before you are ready to publish.
5. Build the `codewind-docs` repo for local testing.
   - A. To ensure that you have the latest content from the `master` branch, don't clone your fork. Instead, enter `git fetch upstream`. Then, create a new branch based on `master` with `git checkout -b <branchname> upstream/<release branch>`.
     - Example: `git checkout -b publish040 upstream/0.4.0`
   - B. Enter `./build.sh` in the `codewind-docs` repo. It checks for internal broken links and displays an error if any exist.
     - If you find broken links, create a new PR to fix them. Merge the PR, and then try to run the `./build.sh` command again.
     - For more information about fixing broken links, see [Checking for broken links](https://github.com/eclipse/codewind-docs/wiki/Checking-for-broken-links).
6. Test.
   - A. Run `./serve.sh`. A URL, such as `http://localhost:4321/codewind/`, is displayed under `Server address:`.
   - B. Copy and paste the server address into your web browser. Look at the docs pages, and see if you can find problems like broken images.
   - C. When you are done looking at the site, press `ctrl-c` to stop the server. You need to stop it to restart it again.
     - In case the port is still in use, and you can't access the server, restart your computer.
     - If you restart your computer and still cannot access the server, you can edit the `serve.sh` file and change all 3 port numbers to any free port, such as `4322`.
   - **Note:** If you run the `./serve.sh` command and receive `ERROR /favicon.ico' not found.`, disregard this error. It is a false positive and discussed in issue (2301)[https://github.com/eclipse/codewind/issues/2301#issuecomment-591004464].

# Pushing to the live site
1. Use `cd ../` to get out of the `Codewind-docs` directory.
2. 