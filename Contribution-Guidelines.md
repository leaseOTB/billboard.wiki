## How do I contribute to a LeaseOTB Project?

### Step 1 - Create your own branch

Use the git CLI to clone the repo to your local machine, then create your own branch off the master branch named after whatever feature you are working on.  If this branch is for an issue, then use the following naming schema:
`git branch [issue#]/[github username]`

For example, if I was working on issue #2, my branch would be named  `2/zachdt`

### Step 2 - Start committing!

When working on a feature or issue, remember to use 'angular-style' commit messages.  These commit messages allow us to easily integrate semantic release into our builds, and keep track of how different contributors add to our codebase.

Learn this commit format here -> https://github.com/angular/angular/blob/master/CONTRIBUTING.md#-commit-message-format

While working on your branch, remember to push your branch to the repo so other engineers can keep track of your progress!

### Step 3 - Open a Pull Request

Once your feature/fix/etc.. is done, and your branch is ready to be merged (to either dev or master), open a Pull Request merging your branch into the codebase.  If a dev branch exists in the repo, always open PRs into dev <- [your branch], if dev does not exist, PRs to master are fine.  Make sure your branch builds successfully on your machine before opening a PR, bad builds will be caught!