# APPLY NEW GITIGNORE EDITS

```shell
git ls-files -ci --exclude-standard -z | xargs -0r git rm --cached
git push
```