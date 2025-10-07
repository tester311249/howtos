## To create a new git repository and push it to GitHub:
### Initialize a new git repo locally:
```
git init
```
### Add files to the repo:
```
git add .
git commit -m "Initial commit"
```
### Create a new repository on GitHub (without a README, .gitignore, or license)
### Link the local repo to the GitHub repo:
```
git remote add origin https://github.com/<username>/<repository>.git
```
### Push the local repo to GitHub:
```
git push -u origin master
```
### Your local repository is now linked to the GitHub repository.   
### For subsequent pushes, you can simply use:
```
git push
```
