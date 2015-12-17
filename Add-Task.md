#add_task.php

## Function to Add a task to the database
    task_id; the id of the task as an int
    task_name; the name of the task as a string
    start_time; the time the task is assigned as datetime
    end_time; the time the task is completed as datetime
    user_id; the id of the user being assigned to the task as an int
    setter_id; the id of the admin assigning the task
    status; the progress of the task as an int
    report; documentation for completed task as a string

### Function add_task($task_id,$task_name,$start_time,$end_time,$user_id,$setter_id,$status,$report); parameters of    the function for passing the values.
       $this->query($str_query); Returns a query with the values