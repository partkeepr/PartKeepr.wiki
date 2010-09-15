# Using dirname instead of complex path manipulations

I often see something like ```dirname(__FILE__) ."../../../src/foo/bar.php"``` or even more complex operations on directory names. It is not only hard to read, but also can cause problems. I prefer to use multiple invokations of dirname to "change" to the higher-level directory. For example, if your file is in src/lib/foo.php and you need to include 3rdparty/lib/bar.php, you can simply use ```dirname(dirname(dirname(__FILE__)))``` from inside foo.php.

