	sudo apt-get install git-core
	git init
	git config --global user.name "XXXXXXXX"
	git config --global user.email "XXXXXX@gmail.com"

	ssh-keygen -t rsa -C "XXXXXX@gmail.com"

	eval "$(ssh-agent -s)"
	ssh-add ~/.ssh/id_rsa
	cat /home/XXXX/.ssh/id_rsa.pub
get key and configure to your git account settings->ssh key section with any name
