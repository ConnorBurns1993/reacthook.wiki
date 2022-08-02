
![Untitled (4)](https://user-images.githubusercontent.com/97809578/182410819-e7a1bdbf-9389-45a8-95d7-fe91c58d4346.png)


## Users
| Column Name   | Data Type     | detail |
| ------------- |:-------------:| -----: |
| id            | INTEGER       | PK, Not Null |
! picture_id | INTEGER |  |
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
| picture_id | INTEGER | |
| body | TEXT | Not Null |
| created_at      | DATETIME     | Not Null |
| updated_at      | DATETIME     | Not Null |

## Comments
| Column Name   | Data Type     | detail |
| ------------- |:-------------:| -----: |
| id | INTEGER | PK, Not Null |
| picture_id | INTEGER | | 
| post_id | INTEGER | Not Null |
| user_id | INTEGER | Not Null |
| parent_comment_id | INTEGER | Not Null |
| body | TEXT | Not Null |
| created_at      | DATETIME     | Not Null |
| updated_at      | DATETIME     | Not Null |

## Likes
| Column Name   | Data Type     | detail |
| ------------- |:-------------:| -----: |
| id | INTEGER | PK, Not Null |
| user_id | INTEGER | Not Null |
| post_id | INTEGER | Not Null |
| comment_id | INTEGER | Not Null |
| created_at      | DATETIME     | Not Null |
| updated_at      | DATETIME     | Not Null |

## Friend_Requests
| Column Name   | Data Type     | detail |
| ------------- |:-------------:| -----: |
| id | INTEGER | PK, Not Null |
| request_id | INTEGER | Not Null |
| requester_id | INTEGER | Not Null |
| created_at      | DATETIME     | Not Null |
| updated_at      | DATETIME     | Not Null |

## Messages

| Column Name   | Data Type     | detail |
| ------------- |:-------------:| -----: |
| id | INTEGER |
| user_id | INTEGER | Not Null |
| recipient_id | INTEGER | Not Null |
| body | TEXT | |
| created_at      | DATETIME     | Not Null |
| updated_at      | DATETIME     | Not Null |

## Pictures

| Column Name   | Data Type     | detail |
| ------------- |:-------------:| -----: |
| user_id | INTEGER |
| post_id | INTEGER |
| comment_id | INTEGER |

