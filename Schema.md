# Users

| column name | data type | details |
| ----------- | ----- | -------- |
| id | integer | not null, primary key |
| email | string | not null, unique |
| username | string | not null , unique |
| hashedPassword | string | not null |
| createdAt | date | not null | 
| updatedAt | date | not null |

# Beers

| column name | data type | details |
| ----------- | ----- | -------- |
| id | integer | not null, primary key |
| name | string | not null, unique |
| breweryId | integer | not null, foreign key |

- breweryId references Breweries table

# Breweries

| column name | data type | details |
| ----------- | ----- | -------- |
| id | integer | not null, primary key |
| name | string | not null |

# Reviews

| column name | data type | details |
| ----------- | ----- | -------- |
| id | integer | not null, primary key |
| beerId | integer| not null, foreign key |
| userId | integer | not null, foreign key |
| rating | numeric(2, 1) | not null |
| comments | text | optional |

- userId references Users table
- beerId references Beers table