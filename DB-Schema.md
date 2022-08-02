
![Untitled (5)](https://user-images.githubusercontent.com/97809578/182456133-ea7e1624-7c42-42f6-bf63-8e7910b94c72.png)

## Users
| Column Name   | Data Type     | detail |
| ------------- |:-------------:| -----: |
| id            | INTEGER       | PK, Not Null |
| first_name    | VARCHAR       |   Not Null  |
| last_name     | VARCHAR       |   Not Null  |
| email         | VARCHAR       |   Not Null, Unique |
| hashed_password   | VARCHAR      |   Not Null  |
| gender        | VARCHAR       |   Not Null |
| location      | VARCHAR    |  Not Null   |
| hometown      | VARCHAR | Not Null |
| relationship_status | VARCHAR |  |
| bio           | TEXT       |     |
| birthday | DATETIME | Not Null |
| created_at      | DATETIME      |   Not Null  |
| updated_at      | DATETIME     | Not Null |

## Posts 
| Column Name   | Data Type     | detail |
| ------------- |:-------------:| -----: |
| id | INTEGER | PK, Not Null |
| user_id | INTEGER | Not Null |
| image_url | INTEGER | |
| body | TEXT | Not Null |
| created_at      | DATETIME     | Not Null |
| updated_at      | DATETIME     | Not Null |

## Comments
| Column Name   | Data Type     | detail |
| ------------- |:-------------:| -----: |
| id | INTEGER | PK, Not Null |
| image_url | INTEGER | | 
| post_id | INTEGER | Not Null |
| user_id | INTEGER | Not Null |
| parent_comment_id | INTEGER | Not Null |
| body | TEXT | Not Null |
| created_at      | DATETIME     | Not Null |
| updated_at      | DATETIME     | Not Null |

## PostLikes
| Column Name   | Data Type     | detail |
| ------------- |:-------------:| -----: |
| id | INTEGER | PK, Not Null |
| user_id | INTEGER | Not Null |
| post_id | INTEGER | Not Null |
| created_at      | DATETIME     | Not Null |
| updated_at      | DATETIME     | Not Null |

## CommentLikes
| Column Name   | Data Type     | detail |
| ------------- |:-------------:| -----: |
| id | INTEGER | PK, Not Null |
| user_id | INTEGER | Not Null |
| post_id | INTEGER | Not Null |
| created_at      | DATETIME     | Not Null |
| updated_at      | DATETIME     | Not Null |



