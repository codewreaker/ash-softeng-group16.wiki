#view_task.php

## Function to view a task from the database
    
     task_id; The task id of a the value to be viewed as an int

### Function view_task($task_id); parameters of the function
        $str_query = "SELECT * FROM `se_task` WHERE taskid=$task_id"; query for selecting task to be viewed
        if(!$this->query($str_query));
            return false; returns nothing if task to be viewed does not exist
        else
            return true; returns the task to be viewed.
        
## Function to fetch all data from the database
    
    $this->query($str_query); Returns a query with the values
   
### Function fetch_task(); fetch function with no parameters
        $str_query = "SELECT * FROM `se_task`"; query method for getting stored tasks
        if(!$this->query($str_query));
            return false; return nothing if the database is empty 
        else
            return true; return stored tasks.
    