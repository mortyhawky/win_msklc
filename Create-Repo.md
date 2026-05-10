#### Create Repo

```ps1
git config --global init.defaultBranch main
git init
git add -Av
git commit -m "$(date)
gh auth login
```
    > GitHub.com
    > HTTPS
    Y
    > Login with a web browser
    copy your xxxx-xxxx one time code Ctrl+Shift+C
    enter
        morty.hawky@outlook.com
        ****-*-*-**
        paste code Ctrl+Shift+V

```ps1
gh auth status
```

```ps1
gh repo create win_msklc --public --source=. --remote=origin
git push -u origin main
```
