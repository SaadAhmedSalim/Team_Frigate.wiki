 First open git bash

1. Type ls to see which directory it is in.

2. To change the path or desired path you want to go to upload your file type

	cd "F:\Course"   (As an example you can select yours)

    To make sure you are in the desired path again type  ls

3.Then initialised git  , type

	1.git init
	2.git config user.name "SaadAhmedSalim"  //(write yours)
	3.git config user.email "shuvroshossain8@gmail.com"    //(write yours)

4.Then type

	1.git remote add origin https://github.com/SaadAhmedSalim/Team_Frigate.git     // this link can be found in clone/download option of yours
	2.git remote -v     // To see your file 
	3.git add *         // To upload your file
	4.git commit -m "SRS"   // what name you want to provide type in the " "
	5.git push origin master

If It's not working , then

5. type 

       1.git fetch origin master

       2.git merge origin master

       3.git fetch origin master :tmp 

       4.git rebase tmp 

       5.git push origin Head :tmp 

       6.git branch -D tmp 

Your file will be uploaded .....

**For Branch :**
     git checkout saad

_// it will switched to saad branch_

     git pull origin master

_// it will fetch all data from master_

     git add .

_// it will add all folder, file if you want to specify the file then _
	_git add "file-name with extensions "_

     git commit -m ""

     git checkout master

_// it will switch to master_

     git merge saad

_// it will merge with master_

     git push -u origin master

_// it will push all unspecified file and folder to the master_


Again  ...

**If there is an existence branch then **

	git branch

**If you want to open a branch **

        git branch <name>

_example : git branch saad _

_// saad will be created as a branch_

        git status 

_// it will check updates _


 


Also to know git command check out this link 

https://github.com/joshnh/Git-Commands