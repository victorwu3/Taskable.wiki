# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `name`            | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |
| `img_url`         | string    | not null                  |             
| `zipcode`         | integer   | not null                  |             
| `password_digest` | string    | not null                  |
| `phone_num`       | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

## `tasks`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

## `users-for-tasks`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `user_id`            | integer   | not null, indexed, foreign key |
| `task_id`            | integer   | not null, indexed, foreign key |  
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `user_id` references `users`  
+ `task_id` references `tasks`

## `days_available`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `day_num`         | integer   | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `day_num` references day of the week


## `time_available`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `time_period`     | integer   | not null                       |  
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `time_period` references morning, afternoon, evening


## `tasker`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `tasker_id`       | integer   | not null, indexed, foreign key |  
| `task_id`         | integer   | not null, indexed, foreign key |  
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
| `task_id`         | integer   | not null, indexed, foreign key |  
| `rate`            | integer   | not null                       |  
| `vehicle`         | integer   | not null                       |  
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`
+ `vehicle` - 0=no car, 1=car, 2=truck
