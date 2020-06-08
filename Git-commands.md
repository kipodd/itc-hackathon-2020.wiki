Create new branch and switch between it and master:\
`git checkout -b my_new_branch`\
`git checkout master`\
`git checkout my_new_branch`

Push to new branch:\
`git add -A`\
`git commit -m "message"`\
`git push origin my_new_branch`

When ready to merge (after pushing to branch):\
`git checkout master`\
`git merge my_new_branch`