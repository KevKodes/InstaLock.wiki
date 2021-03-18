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
| following | array | Not Null, Default: [] |
| followers | array | Not Null, Default: [] |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

### Model Associations:
* Unique index on `[username, email]`
* Migration `hasMany` `Posts` association.
* Migration `hasMany` `Comments` association.
* Migration `hasMany` `Likes` association.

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
* `userId` references `Users` table.
* Migration `belongsTo` `Users` association.
* Migration `hasMany` `Comments` association.
***

## Comments

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| userId | integer | Foreign Key, Not Null |
| postId | integer | Foreign Key, Not Null |
| body | text | Not Null |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

### Model Associations:
* `userId` references `Users` table.
* `postId` references `Posts` table.
* Migration `belongsTo` `Users` association.
* Migration `belongsTo` `Posts` association.
***

## Likes

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| userId | integer | Foreign Key, Not Null |
| postId | integer | Foreign Key, Not Null |
| commentId | integer | Foreign Key, Not Null |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

### Model Associations:
* `userId` references `Users` table.
* `postId` references `Posts` table.
* `commentId` references `Comments` table.
* Migration `belongsTo` `Users` association.
* Migration `belongsTo` `Posts` association. 
* Migration `belongsTo` `Comments` association.  
***
## Visual Aid
![Schema](https://i.postimg.cc/JzGc1Cfx/Data-Base-Schema-Photo-Haven.png)
***





