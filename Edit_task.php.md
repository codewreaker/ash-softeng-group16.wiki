
###Class containing an edit task function

##Function to Edit a task stored in the database
 	
 $task_id;The task id of a the value to be edited
 $task_name;The task name of the task, this is the updated name to be changed
 $start_time;This is the time the task should start
 $end_time;This is the time the task should end
 $user_id;This is the personnel assigned to the task
 $setter_id;This is the id of the admin assigning the task
 $status;This is the progress of the task
 $report;This is for writing a report for the task

##Function e_task ($task_id, $task_name, $start_time, $end_time, $user_id, $setter_id, $status, $report)
 $this->query($str_query); Returns a query with the values