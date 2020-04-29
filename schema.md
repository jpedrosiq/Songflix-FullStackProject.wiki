* **videos**

column name  |    data type    | details
-------------|-----------------|----------
id           | integer         | Not null, primary key
genres_id    | integer| Not null, foreign_key, unique true, indexed
artist_id    | integer | not null, foreign_key, unique true, indexed
year   | integer | Not null
title   | string | Not null

* **artists**

column name  |    data type    | details
-------------|-----------------|----------
id           | integer         | Not null, primary key
name    | string| Not null, unique true

* **genres**

column name  |    data type    | details
-------------|-----------------|----------
id           | integer         | Not null, primary key
type         | string          | Not null


 
* **my_list_items**

column name  |    data type    | details
-------------|-----------------|----------
id           | integer         | Not null, primary key
user_id    | integer| Not null, foreign_key, unique true
video_id  | integer | Not null, foreign_key, unique true

* **users**

column name  |    data type    | details
-------------|-----------------|----------
id           | integer         | Not null, primary key
email    | string| Not null, unique true
password_digest   | string| Not null
session_token   | string| Not null, unique true, indexed
