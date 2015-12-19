### Class containing delete task function

This class contains functions to view all tasks as a list and delete a task stored in the database by id.

* $taskid
The task id of a the value to be deleted or viewed 

`function deletetask($taskid){
         $str_query="delete from task where taskid=$taskid";
		 return $this ->query($str_query);
	}`


***
`function viewtask($taskid){
        $str_query = "SELECT `name`, `description`, `timeStart` FROM `task` WHERE taskid=$taskid";;
            if (!$this->query($str_query)){
                return false;
            } else {
                return true;
        }
    }`


![Task View](http://cs.ashesi.edu.gh/~csashesi/class2016/makafui-amezah/Software%20Engineering/taskview.JPG)