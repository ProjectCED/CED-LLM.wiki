## Creating a new branch (do this BEFORE doing any changes to the code, and switch to main branch before ('git switch main')):

`git checkout -b "ticketnumber-branch-name"`

(keep the quotations)

## Saving changes (locally, so not yet online)

`git add .`

(adds ALL changed files) OR

`git add path/to/file.py`

(to add one file) OR

`git add path/to/folder/`

(to add a folder)

THEN

`git commit -m "what has been changed"`

(keep the quotations)

## To push a new branch to our GitHub:
Save changes first (see above)

`git push --set-upstream origin ticketnumber-branch-name`

(no quotations)

### Pushing to an existing branch (so after making even more changes)
`git push`

(pushes automatically to the same name branch you are on)