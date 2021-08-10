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
- one to many `Recipes`
- one to many `Reviews`

## Recipes 🗒
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| name | string | NULL | |
| userId | integer | NOT NULL | FK |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |

### SQLAlchemy Associations
- many to one `Users`
- one to many `Reviews`

## Reviews ✅ 
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| reviews | text | NULL | |
| userId | integer | NOT NULL | FK |
| recipeId | integer | NOT NULL | FK |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |

### SQLAlchemy Associations
- many to one `Users`
- many to one `Recipes`