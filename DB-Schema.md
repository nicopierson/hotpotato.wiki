# Database Schema

## Users 👤 
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| username | string | NOT NULL | |
| email | string | NOT NULL, UNIQUE | |
| hashedPassword | string | NOT NULL | |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |

### SQLAlchemy Associations
- a 'User' has many `Recipes`
- a 'User' has many `Comments`

## Recipes 🗒
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| img_url | string | NULL | |
| name | string | NULL | |
| user_id | integer | NOT NULL | FK |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |

### SQLAlchemy Associations
- many to one `Users`
- one to many `Comments`

## Recipe Details 🗒
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| ingredients | string | NULL | |
| directions | string | NULL | |
| recipe_id | integer | NULL | FK |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |

### SQLAlchemy Associations
- a 'recipe_id' belongs to `Recipes`

## Recipe Photos 📷 
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| video_url| string | NULL | 
| img_url | string | NULL | 
| recipe_id | integer | NULL | FK |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |

### SQLAlchemy Associations
- a 'recipe_id' belongs to `Recipes`

## Comments ✅ 
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| comment | text | NULL | |
| user_id | integer | NOT NULL | FK |
| recipe_id | integer | NOT NULL | FK |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |

### SQLAlchemy Associations
- many to one `Users`
- many to one `Recipes`

## Follow Join 🤝
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| user_id_follow_owner | integer | NOT NULL | FK | 
| user_id_follower | integer | NOT NULL | FK | 

### SQLAlchemy Associations
- many to many `Users`

## Likes 👍 
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| user_id | integer | NOT NULL | FK |
| recipe_id | integer | NOT NULL | FK |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |

### SQLAlchemy Associations
- many to one `Users`
- many to one `Recipes`
