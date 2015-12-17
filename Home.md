Welcome to the ash-softeng-group16 wiki!
# Se_task.php 
   Class containing the functions; add, edit and delete task  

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
 
## Function to Edit a task already stored in the database
    
   task_id; The task id of a the value to be edited as an int
   task_name; name of the task to be changed if necessary as a string
   start_time; This is the time the task should start and should be changed if the task started late as datetime
   end_time; This is the time the task ended as datetime
   user_id; This is the person being assigned the task as an int
   setter_id; This is the id of the admin assigning the task
   status; This is the current progress of the task as an int
   report; Documentation for the task 
   
### Function edit_task($task_id,$task_name,$start_time,$end_time,$user_id,$setter_id,$status,$report); parameters of the function for passing the values.
    return $this->query($str_query); Returns a query with the values

## Function to delete a task from the database
    
    task_id The task id of a the value to be edited
    
### Function delete_task($task_id); parameters of the function

     $str_query="delete from se_task where task_id=$task_id"; query for deleting a task
     return $this->query($str_query); Returns a query with the values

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
    
