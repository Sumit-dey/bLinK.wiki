<p align="center">
  <a href="https://dbdiagram.io/d/61d6333d3205b45b73d8c1d6"><img src="https://cdn.discordapp.com/attachments/536996013911572484/933130048167370832/Screenshot_680.png"/></a>
</p>



## `Users`
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| userName | varchar| not null, unique|
| email | string | not null, unique |
| hashedPassword | string | not null  |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |


## `Albums`
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| userId | integer | not null |
| title | varchar | not null |

* `userId` references `Users` table


## `Photos`
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| userId | integer | not null |
| albumId| integer | not null |
| photoUrl | varchar | not null |
| content | text |  |

* `userId` references `Users` table
* `albumId` references `Albums` table

## `Comments`
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| userId | integer | not null |
| photoId| integer | not null |
| comment| text | not null  |

* `userId` references `Users` table
* `photoId` references `Photos` table





