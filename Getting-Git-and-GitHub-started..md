These are the steps I used to get a new repository for CharSheet started and set up. I had already made a simple HTML, Css and JavaScript file to upload.

* Downloaded Git from the Git website: https://git-scm.com/downloads
* In Git Bash, I went to the project folder using `cd C:\users\(project)`.
* Followed instructions for adding an existing project to GitHub from _GitHub Help - Adding an existing project to GitHub using the command line_: https://help.github.com/en/github/importing-your-projects-to-github/adding-an-existing-project-to-github-using-the-command-line
* Got "Could not read from remote repository" error.
* Created a new SSH key with Adam Dehaven's instructions: https://adamdehaven.com/blog/how-to-generate-an-ssh-key-and-add-your-public-key-to-the-server-for-authentication/
* Loaded the new SSH key to GitHub with the instructions from _GitHub Help - Adding a new SSH key to your GitHub account_: https://help.github.com/en/enterprise/2.15/user/articles/adding-a-new-ssh-key-to-your-github-account
* Added files with `git status`, `git add (filename)`, `git commit -m "message here"` as well as instructions from here: https://help.github.com/en/github/importing-your-projects-to-github/adding-an-existing-project-to-github-using-the-command-line

__________

Learned how to add, commit and push the first master branch with instructions from VonC on Stack Overflow:

My error: "_fatal: The current branch master has no upstream branch. To push the current branch and set the remote as upstream, use_"

Answer found: https://stackoverflow.com/questions/17096311/why-do-i-need-to-explicitly-push-a-new-branch/17096880#17096880

> The actual reason is that, in a new repo (git init), there **is no branch** (no `master`, no branch at all, zero branches)
>
> So when you are pushing for the first time to an _empty_ [upstream repo](https://stackoverflow.com/questions/2739376/definition-of-downstream-and-upstream/2749166#2749166) (generally a [bare one](http://web.archive.org/web/20130820233326/http://gitolite.com/concepts/bare.html)), that upstream repo has no branch of the same name.
>
> And:
>
> * the [default push policy 'matching'](https://stackoverflow.com/questions/13886042/git-branches-tracking-upstream/13886400#13886400) (push all the branches of the same name, creating them if they don't exist),
> * the default push policy [is now 'simple'](https://stackoverflow.com/questions/10002239/difference-between-git-checkout-track-origin-branch-and-git-checkout-b-branch/10002469#10002469) (push only the current branch, and only if it has a similarly named [remote tracking branch](https://stackoverflow.com/questions/1070496/having-a-hard-time-understanding-git-fetch/1070851#1070851) on upstream, [since git 1.7.11](https://stackoverflow.com/questions/15597959/prevent-that-git-pushes-to-all-branches/15598713#15598713))
> In both cases, since the upstream empty repo has no branch:
>
> * there is no matching named branch yet
> * there is no upstream branch at all (with or without the same name! Tracking or not)
>
> That means your local _first_ push has no idea:
>
> * where to push
> * what to push (since it cannot find any upstream branch being either recorded as a remote tracking branch, and/or having the same name)
>
> So you need at least to do a:
>
> `git push origin master`
>
> But if you do only that, you:
>
> * will create an upstream `master` branch on the upstream (now non-empty repo): good.
> * won't _record_ that the local branch '`master`' needs to be pushed to upstream (`origin`) '`master`' (upstream branch): bad.
>
> That is why it is recommended, for the first push, to do a:
>
> `git push -u origin master`
>
> That will record `origin/master` as a [remote tracking branch](https://stackoverflow.com/questions/3046436/how-do-you-stop-tracking-a-remote-branch-in-git/3046478#3046478), and will enable the next push to automatically push `master` to `origin/master`.
>
> `git checkout master`
> `git push`
> 
> And that will work too with push policies 'current' or 'upstream'.
> In each case, after the initial `git push -u origin master`, a simple git push will be enough to continue pushing master to the right upstream branch.