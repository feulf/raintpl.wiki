RainTPL is an easy PHP template engine, it loads simple HTML templates with tags.
A template can look as the following index.html file:
``` html
    <!DOCTYPE html>
    <html>
    <head>
    <title>{$title}</title>
    </head>
    <body>
        {$content}
    </body>
    </html>
```

By default the templates are saved into the themes folder, which can be changed in the configuration.

## Tags
* {$variable}
* {#constant#}
* {include="template"}
* {if="expression"}
* {loop="$array"}
* {function="function name"}
* {ignore}
* {noparse}


## {$variable}
Variables are the dynamic contents of the template, valorized in the execution of the script with RainTPL assign() method. Variable names are case sensitive.

**example**
``` html
    {$name}, I am your father!
```
**output**
``` html
    Luke, I am your father!
```

You can access array elements using the ```.``` operator and object properties using ```->``` operator:

**example**
```
   {$array.key} 
   {$object->element}
```

### modifiers and operations on variables
You can execute mathematical operations with variables, assignment and even add modifiers. Modifiers are function executed on the variables.

**example**
``` html
   {$a=1}
   {$b=2}
   {$sum=$a+$b}
```
**example**
``` html
    {$title|cut:10} // Hello Wor...
```

## {#constant#}
You can access the constants defined in the PHP code using the tag {#constant#}

**example**
```
    {#URL#}
```
**output**
``` html
    http://raintpl.com
```

## {include="template"}
With this tag you can include external templates as blocks, for example you can include the header and the footer:

**example**
``` html
    <html>
    <body>
    {include="header"}
    here goes the content of the website
    {include="footer"}
    </body>
```
_note: you can use a variable to dynamically load a template, for example ``{include="$page"}``_


## {if="expression"}
Checks an expression and print the code between {if}{else} if the condition is true or {else}{/if} if the condition is false:

**example**
```
    {if="$age<18"}
         minor
    {else}
         adult
    {/if}
```


## {loop="$var"}
This tag allows to loop thru the value of arrays or objects. 

**example**
``` html
    <ul>
    {loop="$weekday"}
        <li>{$key}, {$value}</li>
    {/loop}
    </ul>
```
**output**
``` html
    <ul>
        <li>0, Sunday</li>
        <li>1, Monday</li>
        ...
        <li>6, Saturday</li>
    </ul>
```

Between {loop} and {/loop} a few variables take special values such as:
* {$key}, the key of the current element of the array
* {$value}, the value of the current element of the array
* {$counter}, count the loops starting from 0 increasing each time by 1

Also between {loop} and {/loop} allows you to use:
* {break}, to terminate the loop
* {continue}, to continue into the loop

## {function="function_name()"}
Use this tag to execute a PHP function and print the result. You can pass strings, numbers and variables as parameters.

**example**
``` txt
    {function="date('%Y')"}
```
**output**
``` txt
    2013
```


## {ignore}
Everything between {* and *} is commented out:

using {ignore} and {/ignore}:

**example**
``` txt
    this is a test
    {ignore}
    the {$var} inside the ignore
    {/ignore}
    not to much important.
```
**output**
``` txt
    this is a test
    not to much important.
```

## {noparse}
Everything between {noparse} and {/noparse} won't be compiled:

**example**
``` txt
    {noparse}this is the {$title}{/noparse}
```
**output**
``` txt
    this is the {$title}
```

## {autoescape="off"}
By default autoescape is on, but you can use {autoescape} to turn it off to output HTML code:

**example**
``` txt
    {autoescape="off"}{$safe_variable}{/autoescape}
```
if autoescape is off, the result is:

**output**
``` txt
    <script>console.log('this is safe')</script>
```
but if you don't use {autoescape}, and it has the default value on, the result is this:

**output**
``` txt
    &lt;script&gt;console.log('this is safe')&lt;/script&gt;
```