# Users 

| column name | data type | details |
| :---         |     :---:      |          ---: |
| id  | integer     | not null, primary key  |
| first_name     | string      | not null     |
| last_name | string | not null | 
|email | string | not null, indexed, unique|
| profile_pic | string | optional true | 
| password_digest | string | not null, indexed, unique | 
|created_at | datetime | not null | 
|updated_at | datetime | not null |
 