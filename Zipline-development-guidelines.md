## Pulling in Pull Requests (PRs)

Example for correctly pulling in PR 135.
```bash
(master) $ git checkout -b PR-135
$ curl https://github.com/quantopian/zipline/pull/135.patch | git am
# Clean up commit history
$ git rebase -i master
# Merge (use no-ff for many commits and ff for few)
$ git merge --no-ff --edit
```