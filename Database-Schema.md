# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `name`            | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |           
| `zipcode`         | integer   | not null                  |             
| `password_digest` | string    | not null                  |
| `phone_num`       | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

## `tutor-subjects`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

## `tutors-for-hire`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `user_id`            | integer   | not null, indexed, foreign key |
| `subject_id`         | integer   | not null, indexed, foreign key |  
| `num_completed`      | integer   | not null                       |
| `description`        | text      | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `user_id` references `users`  
+ `subject_id` references `subjects`

## `time_available`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `time_avl`        | integer   | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `time_avl` references day of the week + time period (1 = monday morning, 2 = monday afternoon, 3 = monday evening, 21 = sunday evening)


## `hired tutors`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `tutor_id`        | integer   | not null, indexed, foreign key |  
| `subject_id`      | integer   | not null, indexed, foreign key |  
| `date`            | date      | not null                       |  
| `time_period`     | integer   | not null                       |  
| `rate`            | integer   | not null                       |  
| `completed`       | boolean   | not null                       |  
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `tasker` references an instance of a user hiring a tasker
+ `user_id` references `users`  
+ `task_id` references `tasks`
+ `tasker_id` references `users` - person who is being hired
+ `date` references date of job
+ `time_period` references morning, afternoon, evening
+ index on `[:user_id]`



## `rates`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `subject_id`      | integer   | not null, indexed, foreign key |  
| `rate`            | integer   | not null                       |  
| `level`           | integer   | not null                       |  
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`
+ `level` references rate multiplier based on level of education


## `reviews`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `review`          | text      | not null                       |
| `positive`        | boolean   | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
