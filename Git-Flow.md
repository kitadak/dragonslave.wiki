# Git real' good with Git

It is imperative that you get good with Git. In order to appease our fire'y goddess, one must possess enough the prowess to easilly navigate through the code base temporally and safely introduce changes through good version control practices. In other words, if you're good with Git, you're hot :fire:.

## Git Config

Your git configuration is a file with path `~/.gitconfig`.
In it, you can specify a variety of things, such as:
 - Your name and email
 - Which editor to use
 - Handy aliases to make life easier

and other neat'o things.

Here's an example of a Git config

```
[alias]
    st = status
    b = branch
    ci = commit
    co = checkout
    cp = cherry-pick
    dc = diff --cached
    df = diff
    rb = rebase
    ri = rebase --interactive
[user]
    email = foo@bar.baz
    name = Foo Bar
[core]
    editor = vim
```

Simply copy this into your `~/.gitconfig` (replacing the email and name, of course), and you'll be on your way.
From this point onward, I'll assume you'll have the same aliases as me, so be wary of that.

## Understanding Git

Unlike many version control software, Git uses snapshots to store its contents. This is an important distinction as it allow you to manipulate your files as files, rather than strictly thinking about them like diffs. Nonetheless, when applying changes, Git still tries to resolve them through differences introduced in the snapshots.

There are 3 states where your changes can be. When you make a change in Git, those changes are initially "unstaged". You can think of this state as one where the file is being prepared. When you get your work to a good state, you'd want to "stage" your changes. This means priming them to be added to snapshots in your repository. Finally, after you commit a diff, your staged changes get combined and stored into the version control system. Now, how do we move files between these different stages?

Any file that is changed is initially in your "working directory". You can see what unstaged changes you have by using the command `git st`. They are listed under "Changes not staged for commit" and "Untracked files". Untracked files are simply files that are not in the previous snapshot. As you may expect, a newly initialized git repository would be completely full of untracked files. Now, to move a file to the "staging" area, you would use `git add <filename>`. To quickly add all changes, use `git add -A :/`. Additionally, if you removed a file in the previous snapshot, you would stage that removal using `git rm <filename>`. You can also do this without actually deleting the file using `git rm --cached <filename>`. 

Now that we have our file in the staged area, how do we add additional changes to a file? Well, one would simply add more unstaged changes, and then stage them; the staged area will accumulate those changes. Now, what if we accidentally staged something we did not want to, such as a `.*.sw?` file (curse you vim). In such a case, we would need to unstage that change. This is done using `git reset <filename>` or, if it is a new file, `git rm --cached <filename>`. The changes you have made to those files will again be in an unstaged state, so if you decide to commit, they will not be included in the diff.

Now, after we have moved all the changes we want into the staged area, how do we move them into our repository. We use the command `git ci`. This will bring up an editor that will request us to give a commit message. The commit message is a short sentence that explains what is going on in a diff. Another way to create a commit is `git ci -am '<message>'`. This will add all unstaged changes and put them in a commit with the given message. After running this command, the diffs in your staged area will be bundled into a snapshot, which is viewable using the command `git log`. 

## Working with others in Git

One big problem that Git attempts to solve is allow multiple people to coordinate on the same code base. Git provides some great tools to foster a workflow that allows coders to develop their features while not stepping on the code of their peers.

First, we want to introduce the concept of branching. Branching basically mean starting a new timeline for your changes. While someone could be working on one timeline, those changes would not affect your timeline, because they are on separate branches. To switch between existing branches, you can use the command `git co <branchname>`. Effectively, using this command jumps you to the latest revision of that specific timeline. The default branch you get with every Git repository is called "master". This timeline represents the culmination of all the changes across all collaborators. Although it is the default branch, you should not work directly on this branch. So, what should you do instead?

Well, first thing you want to do is start a new timeline (or create a new branch). This is done using `git co -b <new branchname>`. While your new changes are "based" on top of the changes of in your current branch, all future changes will be separate. On your separate branch, you will develop code, write tests, make mistakes. Regardless of whether or not your code is working or not, make sure to do frequent checkpoints. These commits are local to your timeline, so it's okay. For instance, the commits on my local branch may look like this:

```
commit dffb85fae6d9d38f890aa41cc9a4fac71b814e4a
Author: Eugene Che <eugeneyche@gmail.com>
Date:   Thu Jun 16 00:34:23 2016 -0700

    Even more stuff

commit 48767f01f11040480cf110b30748777bdc2575f7
Author: Eugene Che <eugeneyche@gmail.com>
Date:   Thu Jun 16 00:34:04 2016 -0700

    More stuff

commit 92396a1fb9c30b078b2841658684626ae6a99205
Author: Eugene Che <eugeneyche@gmail.com>
Date:   Thu Jun 16 00:33:46 2016 -0700

    Stuff
```

This is perfectly fine. I'll show you how to clean up those diffs later. Nonetheless, note that these diffs are always at the very front of your timeline. We never want to contaminate our timeline by interspersing other people's work.

Now, let's say you've been working on this one file, but your friend tells you that he has updated that file with some extra functionality. One (bad) way to do this is to do a `git pull`. This will get the changes on the main repository and merge them into your timeline. This is a big no-no! This means that your changes will get contaminated with the changes of someone else; not ideal if your changes should be bundled together. While merging squishes the two timelines together, interspersing the diffs according to the time (in the real world) that they are created, a better alternative is something called "rebasing". Rebasing forces all your diffs in front of whatever timeline you are rebasing on top of. This is much better because it means that all your changes stay together, making debugging and bundling your changes much easier. To do you this, run `git pull --rebase`. This will take the changes you made on this timeline and replay them after the newest event in the pulled timeline. If there are conflicts, you can be sure that your changes will not have side effects on someone else's diff.

Great! Now that you've rebased, it's time to move your code to the main repository. But before you do that, you should clean up your commits. Do a `git log` and find the commit that starts your timeline. In my case, it is:

```
commit 92396a1fb9c30b078b2841658684626ae6a99205
Author: Eugene Che <eugeneyche@gmail.com>
Date:   Thu Jun 16 00:33:46 2016 -0700

    Stuff
```

Now, take the sha256 associated with that diff, e.g. `92396a1fb9c30b078b2841658684626ae6a99205` in this case and copy it into your clipboard. Then run `git ri <sha256>^`. Note the carrot. This means keep rebasing until the parent of this diff (the tip of the timeline your timeline is based off of). This will bring you to an editor that looks like this:

```
pick 92396a1 Stuff                                                                                                                                                        
pick 48767f0 More stuff
pick dffb85f Even more stuff

# Rebase f7c3da8..dffb85f onto f7c3da8 (3 command(s))
#
# Commands:
# p, pick = use commit
# r, reword = use commit, but edit the commit message
# e, edit = use commit, but stop for amending
# s, squash = use commit, but meld into previous commit
# f, fixup = like "squash", but discard this commit's log message
# x, exec = run command (the rest of the line) using shell
# d, drop = remove commit
#
# These lines can be re-ordered; they are executed from top to bottom.
#
# If you remove a line here THAT COMMIT WILL BE LOST.
#
# However, if you remove everything, the rebase will be aborted.
#
# Note that empty commits are commented out
```

Sweet; now we want to bundle these all together while giving it a better commit message. This is done by changing the first commit to "r" or "reword", then the ones following to "f" or "fixup". "fixup" will basically merge the commit into the one before it, and "reword" will allow you to create a better commit message. When you submit this, another editor will prompt you for a new commit message (this time, write a good one :laughing:).

Now that everythings bundled nicely, it's time to push your branch. Use `git push origin <branchname>` while on your timeline to create a branch on Github. Then, on Github, create a pull request for your branch. You can request a code review or simply just merge in the branch. Remember to delete the remote branch if you do complete the pull request.

## Code reviews

Now, let's say you push a branch for code review, but revisions are requested. Luckily, all your diffs are already grouped together, so appending to your current timeline and pushing again should be sufficient to resolve those requests. One aspect we should test out is fixing those commits after getting the diff accepted.

And that's about it. Happy Git'ing. Make Lina proud!

`TODO(eugeneyche): Add more Lina's`