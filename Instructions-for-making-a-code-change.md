If your change isn't trivial, please talk to us before you start working on it -- this helps avoid duplication of effort, and allows us to offer advice and suggestions. For larger changes, it may be better to first create a short doc outlining a suggested implementation plan, and send it to the dev team for feedback.

Our central development branch is master, which should be clean and ready for release at any time. In general, all changes should be done as feature branches based off of master.

Here's how to make a one-off code change. (If you're working on a larger feature, see the instructions at the end.)

Choose a descriptive branch name. It should be lowercase and hyphen-separated, such as fuzzy-rules. Also, it shouldn't start with hotfix or release.

Create a new branch with this name, starting from 'master'. I.e., run:

  `git fetch upstream`

  `git checkout develop`

  `git merge upstream/develop`

  `git checkout -b your-branch-name`

Make commit(s) to your feature branch. Each commit should be self-contained and have a descriptive commit message that helps other developers understand why the changes were made.

You can refer to relevant issues in the commit message by writing, e.g., "Fix issue #105".

If you use Sublime Text, consider installing the SublimeLinter, SublimeLinter-jscs and SublimeLinter-pylint plugins, following the instructions on their respective pages.

Please ensure that the code you write is well-tested.

Before making the commit, start up a local instance of BuildA.Beer and do some manual testing in order to check that you haven't broken anything! After that, ensure that the added code has no lint errors and passes all automated tests (to come).

Check that the changes you've made are exactly what you want them to be, and that you haven't left in anything spurious. You can do this by using a tool like git diff or meld. Make sure to do this before you push.

To actually make the commit and push it to your GitHub fork, run:

  `git commit -a -m "{{YOUR COMMIT MESSAGE HERE}}"`

  `git push origin {{YOUR BRANCH NAME}}`

If any of the tests fail, the push will be interrupted. If this happens, fix the issues that the tests tell you about and repeat the instructions above ('commit' and then 'push').

Please do not use the keyword "Fix #ISSUE_NUMBER" (e.g. Fix #99999) in your commit messages as Github will close the original issue automatically. You can use git commit --amend to rename your commit messages.

When your feature is ready to merge, create a pull request.

Go to your fork on GitHub, select your branch from the dropdown menu, and click "pull request". Ensure that the 'base' repository is the main BuildA.Beer repo and that the 'base' branch is 'master'.

Add a descriptive title explaining the purpose of the PR (e.g. "Fix issue #bugnum: add a warning when the user leaves a page in the middle of an exploration."). The "Fix issue #bugnum: " prefix must be included if this PR resolves an issue on the issue tracker.

If your PR fixes a part of a bigger issue, please do not use the keyword "Fix #ISSUE_NO" in your PR title, PR descriptions or commit messages. As a Github feature, your PR, once merged, will close the first contributor issues while it may not be fully completed yet.

Ensure that the PR description includes the issue number (e.g. "This PR fixes issue #bugnum").
Click "Create pull request".

Important: Manually check the "Files changed" tab on your PR on GitHub to make sure that the list of files you want to submit, and the changes you want to make to each, are correct -- e.g., that you haven't left additional console logging statements in them, or left out important files that should be part of the PR. (If not, please fix this by making additional commits, or by closing this PR and submitting a new one, before requesting a review.)

Request a review from the issue's "owner" (which can be found in a label on the issue) and set the assignee of the PR to be the same person.

N.B.: If your PR is incomplete, please add a list of checkboxes representing the to-do list to the github conversation thread. That lets the reviewer know that you're already aware of those issues, so that they don't spend time telling you things you already know!

N.B.: While you're waiting for a review, it's fine to start work on a new PR. Just make sure to checkout the masterbranch and sync to HEAD before you check out a new branch, so that each of your feature branches is based off the main trunk.

Address review comments until all reviewers give LGTM ('looks good to me').
When your reviewer has reviewed the code, you'll get an email. You'll need to respond in two ways:

Make a new commit addressing the comments you agree with, and push it to the same branch. Ideally, the commit message would explain what the commit does (e.g. "Fix lint error"), but if there are lots of disparate review comments, it's fine to refer to the original commit message and add something like "(address review comments)".

In addition, go to the Files Changed tab, and reply to each comment, choosing the "Start a review" option for the first comment. Each reply should be either "Done" or a response explaining why the corresponding suggestion wasn't implemented. When you've responded to all comments, you can add all your messages to the main thread by submitting the review. All comments must be resolved before LGTM can be given.

Resolve any merge conflicts that arise. To resolve conflicts between 'new-branch-name' (in your fork) and 'develop' (in the BuildA.Beer repository), run:

  `git checkout new-branch-name`

  `git fetch upstream`

  `git merge upstream/develop`

  `...[fix the conflicts -- see https://help.github.com/articles/resolving-a-merge-conflict-using-the-command-line]...`

  `...[make sure the tests pass before committing]...`

  `git commit -a`

  `git push origin new-branch-name`

Once you've finished addressing everything, and would like the reviewer to take another look, please write a top-level comment explicitly asking them to do so, and set them as the Assignee for the PR.

At the end, the reviewer will merge the pull request.

WARNING: Always make commits locally, and then push to GitHub.

Tidy up! After the PR status has changed to "Merged", delete the feature branch from both your local clone and the GitHub repository:

  `git branch -D new-branch-name`

  `git push origin --delete new-branch-name`

Celebrate. Congratulations, you have contributed to BuildA.Beer!