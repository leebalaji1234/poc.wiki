

ruby-1.9.2-p330 [ x86_64 ]
---------------------------

unable to install because of mimetypes-data need >=2.0 ruby



   ruby-2.2.1 [ x86_64 ]
----------------------------

https://github.com/rubycas/rubycas-server/issues/242

parse': (<unknown>): mapping values are not allowed in this context at line 255 column 11 (Psych::SyntaxError)



 * ruby-2.1.5 [ x86_64 ]
------------------------------

1) rvm install 2.1.5
2) rvm use ruby-2.1.5 --default
3) gem install bundler
4) gem install rubycas-server
5) cd /home/siva/.rvm/gems/ruby-2.1.5/gems/rubycas-server-1.1.2/

6) before bundle install add the below gem in gemfile
source "http://rubygems.org"
 gem "bcrypt"
 gem "mysql2"
 gem "activerecord-mysql2-adapter"
gemspec

7) bundle install

8) config.yml
---------------

server: webrick
port: 8081

database:
 adapter: mysql
 database: casserver
 username: root
 password: root123
 host: localhost
 reconnect: true


authenticator:
 class: CASServer::Authenticators::SQL
  database:
   adapter: mysql
   database: cas_authenticator
   user_table: cas_users
   username_column: root
   password_column: root123

9) rubycas-server -c /home/siva/Desktop/config.yml
