RainTPL 2 require PHP > 5 to run. The easiest way to install it and learn how it works is by checking the example in the main folder.

## Install RainTPL
1. Download the main [Rain TPL script](https://github.com/rainphp/raintpl/blob/master/inc/rain.tpl.class.php)
2. Copy it in your library folder for example in ``` inc/rain.tpl.class.php ```.
3. Now create an index.php file:
``` php
    <?php
    require "inc/rain.tpl.class.php";
```
4. Configure Rain TPL:
``` php
    $config = array(
                     "tpl_dir"       => "tpl/test/",
                     "cache_dir"     => "cache/"
    );
    raintpl::configure( $config );
```
5. Init, assign and draw the template:
``` php
    $tpl = new RainTpl;
    $tpl->assign('title','Hello!');
    $tpl->draw('test');
```

## Configurations

* tpl_dir, is the template directory
* cache_dir, where it save compiled templates and cache
* base_url, the absolute base url of your application, eg. ``` php 
raintpl::configure('base_url', 'http://www.raintpl.com'); 
```
* tpl_ext, the extension of your templates
* path_replace, enable/disable the path replace
* path_replace_list, configure what to replace
* black_list, configure what command are not allowed
* check_template_update, enable/disable the control if template was modified by the last compiling
* php_enabled, enable/disable the use of php tags in your template