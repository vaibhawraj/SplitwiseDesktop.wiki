# Exercise 1 : Make your first commit

Step 1. Make a separate folder for the project
Step 2. Ideally, Folder Structure should be:

	+++++COEN275

	+++++++++Project

	+++++++++++++Splitwise

Step 3. Go to project directory
	$ cd /COEN275/Project/Splitwise

Step 4. Initialize local git repository

	$ git init

Step 5. Configure local user

	$ git config --local user.name "Vaibhaw Raj"

	$ git config --local user.email "vaibhaw2020@gmail.com"

Step 6. Add remote repository reference

	$ git remote add origin https://github.com/vaibhawraj/SplitwiseDesktop.git

Step 7. Fetch latest code from "develop" branch

	$ git pull origin master

Step 8. Create your own branch from "master". Note you won't be able to push your changes to remote master

	$ git branch "your_branch_name"

Step 9. Switch to your branch

	$ git checkout "your_branch_name"

Step 10. Verify that you are on your own branch

	$ git branch

Step 11. Create a file "lastNameFirstName.txt" and add your name and email address

Step 12. Check status of git on your project folder. It should show some changes in red

	$ git status

Step 13. Add your changes to commit bucket

	$ git add .

Step 14. Check the status again. You will notice different color

	$ git status

Step 15. Commit your changes with appropriate message

	$ git commit -m "First commit"

Step 16. One last time, check the status

	$ git status

Step 17. Push your changes to remote in your own branch

	$ git push origin "your_branch_name"

Step 18. You can always check list of commits

	$ git log --oneline

Step 19. Final step, once you are sure your code is ready to merge with master. Go to github.com/SplitwiseDesktop and Create a pull request

