# Database Schema

## Users

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| userName | varchar | Not Null, Unique, 30 chars or less |
| firstName | varchar | Not Null, 30 chars or less |
| lastName | varchar | Not Null, 30 chars or less |
| email | varchar | Not Null, Unique, 50 chars or less |
| hashedPassword | string.binary | Not Null |
| photoFile | text | Nullable |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

### Model Associations:
* Unique index on `[username, email]`

***

## Photos

| Attribute Name | Attribute Type | Constraints
|---|---|---|
### Model Associations:
***

## Followers

| Attribute Name | Attribute Type | Constraints
|---|---|---|
### Model Associations:
***

## Feeds

| Attribute Name | Attribute Type | Constraints
|---|---|---|
### Model Associations:
***

## Likes

| Attribute Name | Attribute Type | Constraints
|---|---|---|
### Model Associations:
***

## Comments

| Attribute Name | Attribute Type | Constraints
|---|---|---|
### Model Associations:
***

