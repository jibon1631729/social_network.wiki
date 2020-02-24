Coding Standard

Here we will discuss about our coding standard.Its like to PSR but slightly have difference.Lets first discuss why PSR then we will define our standard.

About PSR
PSR is a standard established by PHP-FIG(PHP Framework Interop Group). PHP has various frameworks and libraries such as Zend Framework and Symfony, but all have slightly different coding standards. So PHP-FIG, having involved members from each framework, established a coding standard that could be used for all PHP frameworks…PSR.
PSR consists of several standards such as PSR-1, PSR-2 and PSR-4. PSR-0 and PSR-4 are coding standards for PHP’s autoloaders, and PSR-1 and PSR-2 are basic coding standards. Currently, PSR-2 is becoming the most common coding standard for PHP.

Coding standerd we will follow
It will likely to PSR .But Slightly have some differenc.These are:
•	Replace \ in namespaces with directory separator /
•	Replace _ in class names with directory separator /
•	Add .php to the end
•	For example, correspondence between class names and file paths are as below:
•	Class Name with NamespaceCorresponding File PathNotes\vendorname\namespace\ClassName/project/path/namespace/ClassName.php\ are replaced with
Again For writing code
•	For class name Class names must be defined in lowerCamelCase EX getFucntion()
•	Only <?php or <?= are allowed for PHP tags
•	Class variables must be defined in lower_snake_case
•	Method names must be defined in lowermecamelCase getPassword()
•	For spaces must be used for indents. Using tabs is not allowed
•	There is no limit to line length, but it should be under 120 characters, and best if under 80
•	You must put a newline before curly braces for classes and methods



Conditional Statements
For conditional statements,
•	No whitespace before (
•	You must not put any whitespaces after (
•	You must not put any whitespaces before )
•	No whitespace after )
Also, use elseif rather than else if.
if ($condition1) 
{
    // ...
} 
elseif ($condition2) 
{
    // ...
}
 else 
{
    // ...
}



