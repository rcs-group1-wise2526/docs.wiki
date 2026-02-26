# Branch Creation Guide

This guide explains how to safely create, work on, and submit changes using branches.  
Following this process keeps everyone's work **organized, conflict-free, and easy to review.**

## Execute a Backlog Item

Once a backlog item (a planned task awaiting implementation) is **assigned to you** on the Project board,  
you'll start by creating a **new branch**, this isolates your work until it's reviewed and merged.


## Step 1: Create a Branch

You can [create a branch](https://github.com/rcs-group1-wise2526/docs/blob/main/Workflow/images/create_branch.png) directly from the [**Project card** on GitHub](https://github.com/orgs/rcs-group1-wise2526/projects/1/views/1).

1. Click **"Create branch"** on the right side of the card.  
2. GitHub will suggest a [branch name](https://github.com/rcs-group1-wise2526/docs/blob/main/Workflow/images/branch_name.png) such as:
```bash
   2-demo-demonstrate-the-workflow
```

3. GitHub automatically creates a [**remote branch**](https://github.com/rcs-group1-wise2526/docs/blob/main/Workflow/images/remote_branch.png) in the repository.
   However, this branch does **not** exist on your computer yet, it only exists on GitHub.

### To start working locally

[Fetch and switch to the remote branch on your computer](https://github.com/rcs-group1-wise2526/docs/blob/main/Workflow/images/create_local_branch.png):
```bash
# 1. Fetch the newest branches from GitHub
git fetch origin

# 2. Create and switch to a local branch that tracks the remote one
git checkout 2-demo-demonstrate-the-workflow
```

**Explanation**

* `git fetch origin` updates your local list of remote branches.
* `git checkout 2-demo-demonstrate-the-workflow`
  creates and checks out a local branch linked to the one on GitHub.

Now you're working safely in your own branch.
You can edit files, test code, and push changes without affecting others.


## Step 2: Make Your Changes

1. Edit or add files related to your task.
2. Test your code or content locally.
3. When ready, [commit your changes](https://github.com/rcs-group1-wise2526/docs/blob/main/Workflow/images/branch_push_work.png):
```bash
git add .
git commit -m "Add my work"
git push
```

**Tip:** Use clear, concise commit messages that describe what you did.
Example:
`git commit -m "Fix evaluation metric for Claude smoke test"`

## Step 3: Open a Draft Pull Request (PR)

After pushing your branch, GitHub will show a [banner](https://github.com/rcs-group1-wise2526/docs/blob/main/Workflow/images/pr_banner.png):

> **"Compare & pull request"**

[Click it to open a **Pull Request**](https://github.com/rcs-group1-wise2526/docs/blob/main/Workflow/images/create_pr.png), and choose:

* **Base branch:** `main`
* **Compare branch:** your new branch

Then [mark it as a **Draft PR**](https://github.com/rcs-group1-wise2526/docs/blob/main/Workflow/images/draft_pr.png) before submitting.

### Why a Draft PR?

* Signals your work is **in progress**.
* Lets teammates view progress, comment, or assist early.
* Keeps the workflow transparent and prevents duplicated effort.

A Draft PR is like a "preview" of your work before it's ready for final review.

## Step 4: Link the PR to the Backlog Item

In your PR description, [include a reference to the Backlog number](https://github.com/rcs-group1-wise2526/docs/blob/main/Workflow/images/link_backlog.png), e.g.:
```markdown
Closes #2
```

This automatically links your PR to the [corresponding backlog card on the Project board](https://github.com/rcs-group1-wise2526/docs/blob/main/Workflow/images/backlog_num.png).
When the PR is merged, the card will automatically move to **"Done."**

## Step 5: Update Until Ready for Review

As you continue working:

* Make additional commits on the same branch.
* Push updates to GitHub normally.
* Once you're finished, click [**"Ready for review"** on the PR page](https://github.com/rcs-group1-wise2526/docs/blob/main/Workflow/images/pr_ready_for_review.png).

This converts your Draft PR into a normal Pull Request that maintainers can review and merge.


## Step 6: After Approval

[Once your PR is approved and merged](https://github.com/rcs-group1-wise2526/docs/blob/main/Workflow/images/pr_merged.png):

* Your code becomes part of the `main` branch.
* [The Backlog moves automatically to **"Done."](https://github.com/rcs-group1-wise2526/docs/blob/main/Workflow/images/backlog_done.png)
* You can safely delete your branch (GitHub usually offers this automatically).

## Summary

This workflow ensures that:

* Each task is developed **in isolation**, avoiding interference.
* Progress is **visible and reviewable** at all times.
* Merging happens **only after review**, keeping `main` clean and stable.
* Every change can be **traced** back to its discussion and backlog item.


**End Result:**
The workflow go from *assigned backlog item to you → branch → draft PR → review → merge*