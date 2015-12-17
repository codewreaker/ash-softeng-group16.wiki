
###Class containing an edit task function

##Function to Edit a task stored in the database
 	
1 $task_id;The task id of a the value to be edited
1 $task_name;The task name of the task, this is the updated name to be changed
1 $start_time;This is the time the task should start
1 $end_time;This is the time the task should end
1 $user_id;This is the personnel assigned to the task
1 $setter_id;This is the id of the admin assigning the task
1 $status;This is the progress of the task
1 $report;This is for writing a report for the task

##Function e_task ($task_id, $task_name, $start_time, $end_time, $user_id, $setter_id, $status, $report)
 $this->query($str_query); Returns a query with the values