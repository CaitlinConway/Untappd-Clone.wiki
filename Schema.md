# Users

| column name | data type | details |
| ----------- | ----- | -------- |
| id | integer | not null, primary key |
| email | string | not null, unique |
| username | string | not null , unique |
| hashedPassword | string | not null |
| createdAt | date | not null | 
| updatedAt | date | not null |

# Drinks

| column name | data type | details |
| ----------- | ----- | -------- |
| id | integer | not null, primary key |
| name | string | not null |
| brewery | string | not null |
| rating | numeric(2, 1) | not null |
| description | text | optional |
| userId | integer | not null, foreign key |

- userId references User table
