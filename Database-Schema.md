## users
| **Column Name** | **Data Type** | **Details** |
| ----- | ----- | ----- |
| id | Integer | not null, primary key |
| email | String | not null, indexed, unique |
| name | String | |
| password_digest | String | not null |
| session_token | String | not null, indexed, unique |
| created_at | Datetime | not null |
| updated_at | Datetime | not null |

## notes
| **Column Name** | **Data Type** | **Details** |
| ----- | ----- | ----- |
| id | Integer | not null, primary key |
| title | String | indexed, unique |
| body | Text |  |
| user_id | Integer | not null, indexed, foreign key |
| notebook_id | Integer | not null, indexed, foreign key |
| created_at | Datetime | not null |
| updated_at | Datetime | not null |

## notebooks
| **Column Name** | **Data Type** | **Details** |
| ----- | ----- | ----- |
| id | Integer | not null, primary key |
| title | String | |
| user_id | Integer | not null, indexed, foreign key |
| created_at | Datetime | not null |
| updated_at | Datetime | not null |

## tags
| **Column Name** | **Data Type** | **Details** |
| ----- | ----- | ----- |
| id | Integer | not null, primary key |
| title | String | not null, indexed |
| user_id | Integer | not null, indexed, foreign key |
| created_at | Datetime | not null |
| updated_at | Datetime | not null |

## tagged notes
| **Column Name** | **Data Type** | **Details** |
| ----- | ----- | ----- |
| id | Integer | not null, primary key |
| note_id | Integer | not null, indexed, foreign key |
| tag_id | Integer | not null, indexed, foreign key |
| created_at | Datetime | not null |
| updated_at | Datetime | not null |