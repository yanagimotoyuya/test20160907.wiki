Welcome to the test20160907 wiki!

##get started
[https://devcenter.heroku.com/articles/getting-started-with-java#introduction]
! this sample app crete then create postress  database in 多分

##howto detail usering in java
(https://devcenter.heroku.com/articles/connecting-to-relational-databases-on-heroku-with-java)

####what is dyno

##
javax.servlet.ServletException: org.postgresql.util.PSQLException: FATAL: database "srzpgehvjaipad" does not exist

???

psql coomand in heroku 
_To establish a psql session with your remote database use heroku pg:psql._


i wanna pull to rocal from heroku remote.

ローカルのpostgres に　role 追加
http://qiita.com/ibara1454/items/40ce2d82926f48cf02bc

CREATE ROLE ryo LOGIN CREATEDB PASSWORD '';

なぜ nomalにpsqlをやるとdatbasenameとしてユーザー名を読むのか？


##test_database 
CREATE TABLE playground (
    equip_id serial PRIMARY KEY,
    type varchar (50) NOT NULL,
    color varchar (25) NOT NULL,
    location varchar(25) check (location in ('north', 'south', 'west', 'east', 'northeast', 'southeast', 'southwest', 'northwest')),
    install_date date
);

[https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-16-04](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-16-04)


#まとめ
comming soon...