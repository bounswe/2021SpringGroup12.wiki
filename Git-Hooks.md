## What is a Git Hook?
A git hook is a script that Git runs before or after pre-determined events such as commit, push, merge. They come with Git pre-installed and does not require anything else to run. You just write your script, place it to the correct directory and Git runs them every time that script is triggered. 

###### Event List:
- [applypatch-msg](https://github.com/git/git/blob/master/templates/hooks--applypatch-msg.sample)
- [pre-applypatch](https://github.com/git/git/blob/master/templates/hooks--pre-applypatch.sample)
- [post-applypatch](https://www.git-scm.com/docs/githooks#_post_applypatch)
- [pre-commit](https://github.com/git/git/blob/master/templates/hooks--pre-commit.sample)
- [prepare-commit-msg](https://github.com/git/git/blob/master/templates/hooks--prepare-commit-msg.sample)
- [commit-msg](https://github.com/git/git/blob/master/templates/hooks--commit-msg.sample)
- [post-commit](https://www.git-scm.com/docs/githooks#_post_commit)
- [pre-rebase](https://github.com/git/git/blob/master/templates/hooks--pre-rebase.sample)
- [post-checkout](https://www.git-scm.com/docs/githooks#_post_checkout)
- [post-merge](https://www.git-scm.com/docs/githooks#_post_merge)
- [pre-receive](https://www.git-scm.com/docs/githooks#pre-receive)
- [update](https://github.com/git/git/blob/master/templates/hooks--update.sample)
- [post-receive](https://www.git-scm.com/docs/githooks#post-receive)
- [post-update](https://github.com/git/git/blob/master/templates/hooks--post-update.sample)
- [pre-auto-gc](https://www.git-scm.com/docs/githooks#_pre_auto_gc)
- [post-rewrite](https://www.git-scm.com/docs/githooks#_post_rewrite)
- [pre-push](https://www.git-scm.com/docs/githooks#_pre_push)


## How to write and run a Git Hook?
Every git hook is basically a script that runs on specific conditions and some of them specific parameters to them. This means to use them to full effect we need to study and learn about them. But even with some basic scripting skills you can increase your productivity greatly. 

Git hooks can be found in `./.git/hooks` folder of every git repository you created. After you wrote your git hook script you need to name it accordingly and place it under the `./.git/hooks` folder.  But you need to remember that git hooks run only locally, and Git never recognizes the `.git` folder. So to share your git hooks with your team you need to place them under another folder to push it to the origin and then provide them with the instructions to run them properly.

## References
- [GitHooks](https://githooks.com/)
- [Git Scm - Git Hooks](https://www.git-scm.com/docs/githooks)
- [Group Wiki Commit Messages Page](https://github.com/bounswe/2021SpringGroup12/wiki/Commit-Message-Convention)