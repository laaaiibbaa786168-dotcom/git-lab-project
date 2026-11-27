# Activity 2 · Missing contact.html

If `git status` lists `modified: contact.html` under “Changes not staged for commit,” the latest changes are still in the working directory. The staging step was skipped, so the changes were never included in a commit. Git pushes commits, so pushing alone cannot upload those edits. If the file itself is missing online, also check that GitHub is displaying the branch you pushed.

```bash
git status
git add contact.html
git status
git commit -m "Save contact page changes"
git push origin main
```

These commands assume the target branch is main. After pushing, check that branch on GitHub for contact.html.
