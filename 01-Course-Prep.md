# Setup

## Go onto github.com and create a repo “udemy-jest-and-rtl”
1. Add a nice description. This will automatically be added to your README (if you add it now, before hitting create repo)
1. If it’s a course code-along, then note the course name, link to the course and the author
1. Add some tags to the repo, what languages and concepts etc.  
1. Create a README
1. Pick a license. I just generally pick the MIT 
1. Hit the Create button

## Before you clone
1. Check that you are happy with your repo description
1. Check that you are happy with your README file
1. Start a Wiki for the repo
    1. This can be done after cloning as it doesn't get cloned with, but while you are in prep-mode just get the basic in place for now
    1. Home Page - created automatically when you create the first page, even if you rename that page
    1. 01 Course Prep page
        * copy the contents of this page and adapt the course name where applicable
    1. 02 Course Notes - copy the intro and table structure from this repo as a start
    1. Useful Resources

## Clone the repo locally
![image](https://user-images.githubusercontent.com/187608/197317725-dc69c050-b729-4dea-906c-b4018f0b52d8.png)

1. Open a Git Bash terminal in the folder where you want to clone the project

![image](https://user-images.githubusercontent.com/187608/197317878-c64cf74e-0158-481f-a50e-d8e6bc5db586.png)

2. Don't create any folders just run: 

```
git clone git@github.com:monello/udemy-jest-and-rtl.git
```

3. Set your GitHub username and password in the gitconfig for this project (mine is different than my work details, that is why I set it per each personal project)

```
cd udemy-jest-and-rtl
git config user.name "monello"
git config user.email "louw.morne@gmail.com"
```

4. Double-check the username and email

```
git config --get user.name
git config --get user.email
```

5. Open the project in VS Code

```
code .
```

## Install a new React app 
This is a Vanilla React app that all projects in the course will branch from
```
npx create-react-app .
```

## Push the new React project
```
git ci -am "chore: created starter react project
git push
```

# Start the Course
## Create each course project in a new branch
1. ensure you are on the `main` branch
```
get co main
```
2. Create a new branch for the project
```
git co -b new-branch-name
```
3. Publish the branch on Github
```
git push -u origin new-branch-name
```

From now on you can just push normally on the branch
```
git push
```











































































