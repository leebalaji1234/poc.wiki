**To Change Other Repository**
	go to project folder -> git remote -v                                                                   
        git remote set-url origin git@github.com:USERNAME/OTHERREPOSITORY.git                                   
**To Add Repository**                                                                                           
        git remote add origin git@github.com:leebalaji1234/poc.git                                              
	git add mongodb-sample                                                                                  
	git status                                                                                              
	git commit -a                                                                                           
	git push origin master                                                                                  

Reference : [Git Commands](http://git-scm.com/book/commands)


**If error comes like this while on git push**

git error: failed to push some refs to

     git pull --rebase origin master
     git push origin master

Reference : [Error Solution](http://stackoverflow.com/questions/24114676/git-error-failed-to-push-some-refs-to)

## To Add Multiple Repository
git add remote <(instead of origin)name> <https://git-socials.git>

Example : 

git add remote publicacc https://github.com/leebalaji1234/poc.git

To see git configs list: git config --list