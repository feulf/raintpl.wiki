## Version 2.7 (in development)

* error management with Exception
* sanitize template vars

## Version 2.6.5 (stable)
* bug fix for assignment operator = , now {$one=1} is compiled to <?php $one=$this->var['one']=1;?>

## ToDo / Ideas
* tag plugins and functions plugins 
* debug template (probably in next version) 
* shorter tags {loop="$list"} to {loop list} also with possibility to use foreach {loop list as key => value}
{if="$a==$b"} {if a == b }
* Raintpl as Singleton class or Static methods class. Assign the value directly from the draw() function
* APC to save template on shared memory