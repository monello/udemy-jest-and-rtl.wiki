# Setup

See: https://docs.google.com/document/d/1u4xPgPPN5S9lnzJa6PwFbnwRu3k4xdJzehKX73L5q18/edit

## Go onto github.com and create a repo “new-project-name”
1. Add a nice description. 
1. This will automatically be added to your README (if you add it now, before hitting create repo)
1. If it’s a course code-along, then note the course name, link to the course and the author
1. Add some tags to the repo, what languages and concepts etc.  
1. Create a README
1. Pick a license
1. I just generally pick the MIT 
1. Hit the Create button

## Clone the repo locally
1. `git clone git@github.com:monello/new-project-name.git`
1. Set you github username and password in the gitconfig for this project (mine is different that my work details, that is why i set it per each personal project)
```
git config user.name "monello"
git config user.email "louw.morne@gmail.com"
```

1. Double check the username and email
```
git config --get user.name
git config --get user.email
```

## Install a new react app 
This is a Vanilla React app that all projects in the course will branch from
```
npx create-react-app .
```

## Push the new react project
```
git ci -am "chore: created starter React project
git push
```

# Start the Project
## create each course project in a new branch
1. ensure you are on the `main` branch
```
get co main
```
2. create a new branch for the project
```
git co -b new-project-name
```
3. Publish the branch on Github
```
git push -u origin new-project-name
```

From now on you can just push normally on the branch
```
git push
```











































































