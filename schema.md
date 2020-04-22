* **movies**

column name  |    data type    | details
-------------|-----------------|----------
id           | integer         | Not null, primary key
genres_id    | integer| Not null, foreign_key, unique true, indexed
year   | integer| Not null
director_id   | integer| Not null, foreign_key, unique true, indexed
rating   |integer| Not null
list_id   | integer| optional, foreign_key, unique true
title   | integer| Not null


* **tv_shows**

column name  |    data type    | details
-------------|-----------------|----------
id           | integer         | Not null, primary key
genres_id    | integer| Not null, foreign_key, unique true, indexed
year   | integer| Not null
creator_id   | integer| Not null, foreign_key, unique true, indexed
rating   |integer| Not null
list_id   | integer| optional, foreign_key, unique true
title   | integer| Not null

* **castings**

column name | data type | details
------------|-----------|-------------
id | integer | not null, primary key
movies_id | integer | optional, foreign key, unique true
tv_shows_id| integer | optional, foreign key, unique true
actor_id | integer| not null, foreign key, unique true

* **actors**

column name  |    data type    | details
-------------|-----------------|----------
id           | integer         | Not null, primary key
name    | string| Not null, unique true

* **episodes**

column name  |    data type    | details
-------------|-----------------|----------
id           | integer         | Not null, primary key
seasons_id    | integer| Not null, foreign_key, unique true, indexed
number   | integer| Not null
title   | string| Not null

* **seasons**

column name  |    data type    | details
-------------|-----------------|----------
id           | integer         | Not null, primary key
tv_show_id    | integer| Not null, foreign_key, unique true, indexed
number   | integer| Not null

* **genres**

column name  |    data type    | details
-------------|-----------------|----------
id           | integer         | Not null, primary key
type         | string          | Not null
 
* **likes**

column name  |    data type    | details
-------------|-----------------|----------
id           | integer         | Not null, primary key
movies_id    | integer| optional, foreign_key, unique true
tv_show_id   | integer| optional, foreign_key, unique true

* **my_lists**

column name  |    data type    | details
-------------|-----------------|----------
id           | integer         | Not null, primary key
user_id    | integer| foreign_key, unique true

* **users**

column name | data type | details
------------|-----------|-------------
id | integer | not null, primary
name | string | not null
account_id | integer| foreign_key, unique true, indexed

* **accounts**

column name  |    data type    | details
-------------|-----------------|----------
id           | integer         | Not null, primary key
email    | string| Not null, unique true
password_digest   | string| Not null
session_token   | string| Not null, unique true, indexed
