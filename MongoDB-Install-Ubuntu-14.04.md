Login as root user & follow below commands

	apt-key adv --keyserver keyserver.ubuntu.com --recv 7F0CEB10
	echo "deb http://downloads-distro.mongodb.org/repo/ubuntu-upstart dist 10gen" | tee -a /etc/apt/sources.list.d/10gen.list
	apt-get -y update
	apt-get -y install mongodb-10gen
Verifying installation by runs follow commands

	ps aux | grep mongo

Once Command executed output looks like below
	mongodb    569  0.4  6.4 627676 15936 ?        Ssl  22:54   0:02 /usr/bin/mongod --config /etc/mongodb.conf

Finally verifying mongo service is running by using follow command
	sudo service mongodb status/start/restart
