1. Commit your local changes with the following comments
```bash
# add all your change files (not recommend, it is better add files individually)
git add .

# leave commit for changes
git commit -m "(what your change)"
```

2. Pull code from `develop` branch to your remote branch (i.e. `martin/comm`)

- Click `Pull requests` button on the Github navbar.
- Click `New pull request`
- Select base as your branch (i.e. `martin/comm`)
- Select compare as `develop`
- Select `Create new pull request`
- (Optional) leave some commit if need
- Select `Create new pull request`
- Click `Merge pull request`

3. Pull codebases from your remote branch (i.e. `martin/comm`) to your local branch (i.e. `martin/comm`)
```bash
# make sure you are on your own branch
git branch

# pull from remote
git pull origin your_branch_name

# if you have conflict, resolve it

# before push, check if everything is all set
git status

# push ro remote
git push origin your_branch_name
```

4. Raise PR to your team lead