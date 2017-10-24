# Users 

| column name | data type | details |
| :---         |     :---:      |          ---: |
| id  | integer     | not null, primary key  |
| first_name     | string      | not null     |
| last_name | string | not null | 
|email | string | not null, indexed, unique|
| profile_pic_url | text | optional true | 
| password_digest | string | not null, indexed, unique | 
|session_token| string | not null | 
|created_at | datetime | not null | 
|updated_at | datetime | not null |
 
# Events 
| column name | data type | details |
| :---         |     :---:      |          ---: |
|id   | integer    | not null, primary key    |
|category_id | integer | not null, foreign key, indexed |
| organizer_id | integer | not null, foreign key for user, indexed |
| name | string       | not null     |
| description | text | not null |
|location | string | not null | 
|event_picture | string | optional true | 
| ticket_type | string | not null | 
|price | integer | optional true | 
| start_date | string | not null | 
| start_time | string | not null |
| end_date | string | not null | 
|end_time | string | not null | 

# Categories 
| column name | data type | details |
| :---         |     :---:      |          ---: |
| id  | integer     | not null, primary key    |
| name     | string      | not null      |

# Attendants 
| column name | data type | details |
| :---         |     :---:      |          ---: |
| id  | integer    | not null, primary key  |
| user_id     | integer      | not_null, foreign key, indexed     |
| event_id | integer | not_null, foreign key, indexed | 
