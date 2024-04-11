Though all of our work will be done in branches, specific to each task, there are many circumstances where we may wish to update other branches from our working branch. This is where merging becomes useful. 

## Git Merge
When you make commits to your working branch, those commits will **only** be reflected in that branch. Likewise, when a commits are made to the master branch, those commits will not be reflected in other branches, such as your working branch. To add commits from one branch to another, we use git merge. 

To merge commits from another branch to yours, use the following command:

>[!IMPORTANT]
> You must run this command inside of the `aroprint` directory or a sub-directory. 

>[!TIP]
> use `git status` to check your current branch. `merge` will merge into your current branch.

```bash
git merge <branch>
```

Replace `<branch>` with the name of the branch whose commits you wish to merge. 

>[!TIP]
> You do not need to type the whole name of the branch. You can type the first few characters, then press `tab` to autocomplete. 
> For example, to merge from the branch: `7-build-pipeline-and-setup-code-validation`, simply type `git merge 7`, and press `tab to autocomplete`

## Updating From Master
As you make changes in your current working branch, the master branch will get ahead as commits are made to it. If your working branch is missing something from master that you wish to update (for example, an added package), you should merge commits from `master` into your working branch. To do so, run 
```bash
git merge master
```
Your branch will now be up-to-date with master.

## Merging Your Code to Master
This repository is setup to block direct merges to the master branch. This is to prevent faulty code from being deployed. Because of this, you will have to create a git pull request after pushing commits on your branch. 

In git, go to the [pull requests tab](https://github.com/kuederleR/aeroprint/pulls) and select 'Create Pull Request'. You can then select the branch you would like to merge into master. When you create the pull request, GitHub will run a list of checks automatically based on the yaml files in the aeroprint/.github/workflows directory. This will run four checks:
1) C++ compile
  - This check compiles c++ code -- not particularly relevant for most of this project
2) ROS compile
  - This ensures all ROS packages will compile correctly
3) Formatting
  - This uses the [python black](https://pypi.org/project/black/) tool to reformat code.
4) Lint
  - This check ensures all code is formatted properly.

>[!IMPORTANT]
> All of these checks must be passed before you merge into the master branch.
> If **any** of the checks fail, read the output and correct any errors. Then, try the pull request again after your code has been updated and pushed again.