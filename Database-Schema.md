# Database Schema
## `runners`

| column name       | datatype           | details  |
| ------------- |:-------------:| -----|
| id      | integer | not null, primary key |
|   userName    | String      | not null, unique  |
| email | String      | not null, unique    |
| weight | integer      | not null    |
| height | String      | not null    |
| age | integer      | not null    |
| hashedPassword | String      | not null    |
|  created_at | timestamp      | not null    |
|  updated_at | timestamp      | not null    |
* userName `unique:true`
* Email `unique: true`
* many to many relationship with friends
## 

## `runs`

| column name       | datatype           | details  |
| ------------- |:-------------:| -----|
| id      | integer | not null, primary key |
|   startPoint    | float      | not null  |
| endPoint | float      | not null    |
| distance | float      | not null    |
| time | float      | not null    |
| completed | boolean      | not null    |
| runnerId | int      | not null    |
|  created_at | timestamp      | not null    |
|  updated_at | timestamp      | not null    |
* `runnerId` references `runners` table
## 

## `runnersruns`

| column name       | datatype           | details  |
| ------------- |:-------------:| -----|
| runnerId      | integer | not null |
| runId      | integer | not null |
* `runnerId` references `runners` table
* `runId` references `runs` table
## 

## `comments`

| column name       | datatype           | details  |
| ------------- |:-------------:| -----|
| id      | integer | not null, primary key |
|   body    | String      | not null  |
| runId | integer      | not null   |
| authorId | int      | not null    |
## 

## `friends`

| column name       | datatype           | details  |
| ------------- |:-------------:| -----|
| userOneId      | integer | not null |
| userTwoId      | integer | not null |
## 

## `pending_friends`

| column name       | datatype           | details  |
| ------------- |:-------------:| -----|
| requesterId      | integer | not null |
| acceptorId      | integer | not null |
## 