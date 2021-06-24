When contributing upstream, we want to avoid accidentally including changes unique to Detroit or other irrelevant history.

To only contribute the relevant changes, we need to cherry-pick the relevant commits onto a branch based on the head of `upstream/master`.

1. After merging your changes into `main` they'll have been squashed into a single commit (or multiple commits, if the work spanned multiple branches/merges) Use `git log` to get the commit ids of the changes you want to contribute.
2. Ensure your local upstream tracking branch is up to date  (Bloom's main branch is `master`).  
`git fetch upstream master`
3. Create a new branch based on the `head` of `upstream/master`.  
`git checkout -b contribute/username-feature upstream/master`
4. Cherry pick the relevant commits onto your new branch.  
`git cherry-pick <commit id>`
5. Push it up to our repo.  
`git push -u origin contribute/username-feature`
6. Go to the Github UI and open a PR against `bloom-housing/bloom`'s `dev` branch.

If you have a lot of merge issues, try steps 1-3 again but use `upstream/dev` instead to get Exygy's most recent changes. It seems like `master` is their more stable "release" branch, and `dev` is the current in-progress work.

