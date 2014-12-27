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