This will be the documentation of assignment 1. 

**1. create a GitHub issue for devops learning update the learning in your text file and keep updating the progress:**

Step 1: Open up my GitHub repository.
Step 2: Navigate to the issues tab. 
Step 3: Create a new issue. 
Step 4: Save the issue and add the proper tags to them.

============================================================================================================================================

**2. create private repo and establish the connection to work with private repo**

Step 1: Open up the GitHub application
Step 2: Create a new private repository.
Step 3: Go into the git bash. 
Step 4: Run the ssh-keygen -t rsa command and save the private and public key in the default file.
Step 5: Generate a passphrase when queued.
Step 6: Remember the file where the public key was saved, and copy the absolute path of that file. 
Step 7: Run the cat command along with the absolute path of the public key file
Step 8: Copy your public key from the git bash
Step 9: Navigate to your github application and go to your profile settings -> SSH and GPG keys -> NEW SSH -> paste your SSH key
Step 10: Navigate back to your git bash and run the ssh -T git@github.com command. 

============================================================================================================================================

**3. forking; fork my repo make the changes and create a pull request**

Step 1: Go to the repository that you wish to fork in github.
Step 2: Click on the fork button in the upper right corner of the github application. 
Step 3: Create fork
Step 4: Make desired changes to files and directories within the repository
Step 5: Create a pull request to be sent to the owner of the repository.


=========================================================================================================================================================

**4. setup upstream branches**
Step 1: Create a branch in local repository using the git branch [NewBranchName] command.
Step 2: add, remove, or make any desired changes to the files within the newly created branch. (optional)
Step 3: Run the git push -u origin [NewBranchName] command in order to add the new branch to your remote repository with upstream enabled. 



=========================================================================================================================================================

**5. Demonstrating git fetch and git pull**
If I wish to grab files from my remote repository, but do not wish to overwrite or delete any files that are currently on my local repository, I would use the git fetch command. With the git fetch command, however, the local and remote repository will not be fully merged, so the git push command will not work until the two repositories are merged. 

The git pull command will copy the remote repository and will delete/overwrite all files that are within the local repository. This makes it easier for the local repository to run push commands to the local repository, as once it is committed, the local and the remote repos will be fully merged or identical.


