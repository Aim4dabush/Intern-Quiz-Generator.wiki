## Project Instructions

### Github Conventions

1. Never work on the master branch. Always create your own dev branch.
2. Branch name convention will be first name, first initial of last name, and followed by "Dev".
   - Example my name is Edward Arasato so my branch name will be `EdwardADev`
3. Make sure to break up your work and push after each part is done. Typically it should be create page and/or component, then fetch data from API, then html with data, and then any functionality.
4. Always update your branch every day before you start working even if you think there is nothing to update by using `git fetch origin`.
5. Never merge your work until I have approved the work. Make sure to message me when you make a pull request.

### Cloning

1. Go to the repository and copy the https url.
2. In your local terminal enter `git clone ` then paste the url after clone.
3. Once cloned navigate to the folder Intern-Quiz-Generator by `cd Intern-Quiz-Generator`.
4. Once in the folder be sure to install dependencies with `npm install` or `npm i` for short.
5. After installation immediately make your branch with `git checkout -b ` and then your dev branch name.
   - **Note: Make sure to follow the dev branch naming convention mentioned in the "Conventions" section.**
   - Note: *You can create more branches off of your dev branch if you would like. I'll put instructions for that in the next section.*
6. Then navigate to your newly created dev branch with `git checkout ` and then the dev branch you created.
7. Any questions please ask.

### Making A Pull Request

1. When you are ready to push your work add your files with `git add ` the files you are pushing or `git add .` if you are adding all files.
2. Make a commit with `git commit -m ` and then put your message in quotations.
3. Commit messages should include the page or component you worked on and a brief description of what you did. You can ask me if you're unsure.
   - Example "Login Page - created username and password fields"
4. Then push your work with `git push origin ` and then your dev branch.
5. Now go to the repository and click "Pull Requests".
6. Click the green button that says "New Pull Request".
7. You'll see a title that says "Compare Changes". Under that, you'll see two drop-down menus that say master.
8. Click the right one that says compare and find your dev branch and click it.
9. A blue banner will appear that says "Create Pull Request". Click it.
10. You'll be taken to a screen to make a comment if you choose. Once you're done click the green button that says "Create Pull Request".
11. Once you create a pull request you won't be able to click merge until someone has reviewed and approved your work. You won't be able to approve your own work.
12. **NEVER CLICK THE BOX THAT FORCES THE MERGE WITHOUT APPROVAL**
13. Once someone approves your pull request you'll see a button that says merge pull request.
14. It will ask to confirm the merge and click the button that says "Confirm Merge".
14. Once you merge you'll be given an option to delete your branch. Click delete branch. (It's ok because it will only delete it on the repository and not your computer)

### Branching and Merging off your dev branch

1. **This section is optional but is helpful so if you want to play around with the code you won't mess up your dev branch.**
2. You should already be in your dev branch. (For the instruction I will call the dev branch EdwardADev)
3. Create the branch you would like to use with `git checkout -b ` and then your branch name. (For the instruction I will call this branch Test)
   - **Note: Does not need to follow the naming convention since we will never see this branch.**
4. Navigate to the branch with `git checkout Test`.
5. Once you are finished and satisfied add your file changes with `git add ` and the file path to the file you changed or `git add .` if you want to add all file changes. 
6. Then commit your changes with `git commit -m ` and your message in quotations.
7. Switch back to your dev branch with `git checkout EdwardADev`.
8. Merge the two branches with `git merge Test`.
9. Now you can push your work with `git push origin EdwardADev`.
10. Go to the repository to make a pull request.

### Check branches
1. In the command line enter `git branch`.
2. You'll see a list of all the active branches.
3. The branch with "*" next to it is the branch you are currently on. 

### Deleting a branch
1. Make sure you are not on the branch you want to delete.
2. In the command line enter `git branch -D ` and then the name of the branch you want to delete

### Project File Organization
1. Pages folder is reserved for routing.
3. Component folder is reserved for any other jsx files.
4. Within Component folder create a folder of the component you are creating.
   - Example if I want to create a form the folder would be called "login-form"
   - Within the folder my jsx file would named "LoginForm.jsx" and "LoginForm.css" if I need styling.
5. You then import any components into the page you want to display.
   - Example in the pages folder in "LoginPage.jsx" file i would import "LoginForm.jsx" file.
6. Any questions please ask.
