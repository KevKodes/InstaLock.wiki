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
| profileImage | text | Nullable |
| following | array | Default: [] |
| followers | array | Default: [] |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

### Model Associations:
* Unique index on `[username, email]`

***

## Posts

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| userId | integer | Foreign Key, Not Null |
| photoURL | text | Nullable |
| caption | text | Nullable |
| vaulted | Boolean | Not Null, Default: False |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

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

