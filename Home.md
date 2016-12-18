#environment
Working with server: jetty/9.2.11.v20150529
Servlet Specification: 3.1
JSP version: 2.3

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

* heroku pg:psql --app test20160907*


##test_database 
CREATE TABLE playground (
    equip_id serial PRIMARY KEY,
    type varchar (50) NOT NULL,
    color varchar (25) NOT NULL,
    location varchar(25) check (location in ('north', 'south', 'west', 'east', 'northeast', 'southeast', 'southwest', 'northwest')),
    install_date date
);

[https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-16-04](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-16-04)

##production database
create table notebook_posts(
   key            char(008)     primary key,
   post_title text,
   post_content text,
   post_timestamp timestamp
);

//insert sample to this db.
insert into post_notebook (post_title,post_content) value ("test1","test2");
insert into notebook_posts (key,post_title,post_content,post_timestamp) values (1,'test1','test2','2016-11-02');

serialにしたい。というかするんだった。

//削除 して
ALTER TABLE notebook_posts DROP key;
add id serial PRIMARY KEY,
//追加　しなおす
ALTER TABLE notebook_posts ADD key serial primary key;
//先頭に移動したい
>postgresqlの初心者の多くからよく、テーブル内の列の位置を変更することはサポートされているかどうか聞かれます。 今のところサポートされていません。 列の位置を変更したいのであれば、テーブルを再作成するか、新しい列を追加してデータを移動するかのいずれかを行う必要があります。
ええ。。。まじか。
https://wiki.postgresql.org/wiki/Alter_column_position/ja


#まとめ
comming soon...

###tasks
I wanna do useing map in map 
http://stackoverflow.com/questions/5056708/storing-hashmap-in-a-hashmap


##timestamp -> datetime
[http://alvinalexander.com/java/java-timestamp-example-current-time-now](http://alvinalexander.com/java/java-timestamp-example-current-time-now)

and 


``timestamp - > String S = new SimpleDateFormat("MM/dd/yyyy").format(myTimestamp);``

##encoding.
なぜかデフォルトだと、見慣れない文字コードになる。


##jquery とか　bootstarpとか
[http://www.webjars.org/](http://www.webjars.org/)
使うのがいいみたい

####APD
わからなくなりました
WEB-INFとか
[https://www.eclipse.org/jetty/documentation/9.4.x/configuring-webapps.html](https://www.eclipse.org/jetty/documentation/9.4.x/configuring-webapps.html)

APD
難しいなら、CDNでいいんんじゃない？

##targetに書いとけばローカルにとけば、、
ローカル変数


standard convention  =　標準規約

###カラムの追加
ALTER TABLE notebook_posts ADD status text DEFAULT 'active'

ALTER TABLE notebook_posts ADD status text DEFAULT 'active'
ALTER TABLE notebook_posts ADD image bytea DEFAULT null;//テーブル追加