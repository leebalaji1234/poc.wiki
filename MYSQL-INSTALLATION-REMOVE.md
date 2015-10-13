sudo apt-get install mysql-server
sudo apt-get install mysql-client
sudo apt-get install libmysqlclient-dev
gem install mysql2

# REMOVE
sudo apt-get --purge remove mysql-client mysql-server mysql-common
sudo apt-get autoremove

sudo rm -rf /etc/mysql/