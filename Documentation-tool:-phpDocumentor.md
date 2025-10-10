![PHPDocumentor Logo](https://symfony.com/uploads/projects/phpdocumentor.png)

# PHPDocumentor Documentation  
**PHPDoc**

---

## Introduction  

### 1. What is phpDocumentor?  
phpDocumentor is a **documentation generator for PHP**. It allows developers to write **structured comments (DocBlocks)** directly in their code to describe classes, methods, functions, properties, and files.  

From these comments, phpDocumentor automatically generates **clean, formatted documentation** (usually in HTML) that explains the codebase and how to use it.  

It also integrates with many IDEs, providing **autocompletion, inline hints, and quick navigation** based on the PHPDoc annotations.  

In short, phpDocumentor makes PHP code easier to understand, maintain, and share by turning DocBlock annotations into professional documentation.  

---

### 2. Basic Syntax  

PHPDoc comments start with `/**` and end with `*/`. Inside, you can add a description and optional tags.  

#### Example: Simple DocBlock
```php
/**
 * Adds two numbers together.
 *
 * @param int $a The first number
 * @param int $b The second number
 * @return int The sum of the two numbers
 */
function addNumbers(int $a, int $b): int
{
    return $a + $b;
}
3. phpDocumentor Tags and Their Meaning
Tag	Description
@param	Documents a function or method parameter (type, name, description).
@return	Describes the return value and type of a function or method.
@var	Declares the type of a variable or class property.
@example	Links to or provides a usage example of the documented code.
@see	References related code, classes, or external documentation.
@author	States the author of the file, class, or code element.
@version	Indicates the version of the element or package.
@since	Specifies when an element was introduced.
@deprecated	Marks code as outdated and may suggest an alternative.
@throws	Documents exceptions that a method or function may throw.
@license	Provides licensing information for the code.
@file	Describes the overall purpose of a file.
@constant	Documents a class constant or global constant.
@readonly	Marks a property as read-only.
@private	Indicates a method or property is private.
@protected	Indicates a method or property is protected.
@public	Explicitly marks something as public.
@class	Defines a class.
@interface	Defines an interface.
@trait	Defines a trait.
@extends	Indicates that a class inherits from another class.
@implements	States that a class implements an interface.
@uses	Declares that a class, method, or property uses another element.
@method	Documents magic or dynamically defined methods.
@property	Documents dynamic or magic properties.
@package	Groups related elements into a package.
@subpackage	Defines a subpackage within a package.
@category	Categorizes classes or functions into a group.
@internal	Marks code as internal-only (hidden from public docs).
@ignore	Excludes an element from the generated documentation.
@tutorial	Links to a tutorial or learning resource.

Installation
There are three recommended ways to install phpDocumentor:

Using Docker (recommended)

Using Phive

Using Composer

Downloading a PHAR file (stand-alone)

1. Using Docker (Recommended)
If you have Docker installed, you can run phpDocumentor without installing any dependencies:

bash
Copy code
docker run --rm -v "$(pwd):/data" phpdoc/phpdoc:3
To make it easier to use, create a command alias:

bash
Copy code
alias phpdoc="docker run --rm -v '$(pwd):/data' phpdoc/phpdoc:3"
After doing this, you can run phpDocumentor globally from any directory using:

bash
Copy code
phpdoc
2. Using Phive
If Phive is installed globally, run the following command:

bash
Copy code
phive install phpDocumentor
Once installed, phpDocumentor can be executed directly from the terminal.

For more information, visit the Phive Website.

3. Using Composer
If you use Composer in your project, add phpDocumentor as a dependency:

bash
Copy code
composer require phpdocumentor/shim --dev
Run phpDocumentor from your project:

bash
Copy code
vendor/bin/phpdoc run -d . -t docs/api
4. Stand-alone (PHAR File)
You can download the latest .phar file from:

https://phpdoc.org/phpDocumentor.phar

GitHub Releases

Run it using PHP:

bash
Copy code
php phpDocumentor.phar run -d . -t docs/api
Or make it executable and move it to a system-wide folder:

bash
Copy code
chmod +x phpDocumentor.phar
mv phpDocumentor.phar /usr/local/bin/phpDocumentor
Now, you can run it globally:

bash
Copy code
phpDocumentor run -d . -t docs/api
System Requirements
If you are using Docker or GitHub Actions, skip this section — dependencies are pre-installed.

Otherwise, make sure you have:

PHP 8.1.2 or higher

The mbstring PHP extension

(Optional) PlantUML for generating UML diagrams

Usage
1. Documenting Code
Add DocBlocks above each function, class, or file.

Simple Example:

php
Copy code
/**
 * Retrieves a user by email.
 */
function getUserByEmail(string $email) {
    // code...
}
Detailed Example:

php
Copy code
/**
 * Retrieves a user by email.
 *
 * @param string $email The email address of the user.
 * @return User The user object.
 * @throws NotFoundException If the user is not found.
 */
function getUserByEmail(string $email): User {
    // code...
}
It’s better to document all your code briefly than only a few functions in detail.

2. Generating Documentation
Once your code is documented, run phpDocumentor:

bash
Copy code
phpdoc run -d . -t docs/api
Flag	Description
-d	Directory containing PHP files
-t	Target directory for generated docs

phpDocumentor will generate HTML documentation that can be opened in a browser.

Advantages and Disadvantages
Advantages
Self-Documentation: Keeps documentation close to the source code for easy maintenance.

Automated Documentation: Automatically generates up-to-date HTML documentation.

IDE Integration: Provides autocompletion and inline help in supported IDEs.

Type Checking Support: Helps identify type mismatches and improve code accuracy.

Disadvantages
Maintenance Overhead: DocBlocks must be kept up to date with code changes.

Risk of Outdated Docs: If not maintained, documentation can become inaccurate.

Learning Curve: New developers need to learn the tagging syntax.

Possible Redundancy: Some DocBlocks may repeat obvious code information.

Summary
phpDocumentor is a powerful PHP documentation tool that helps developers write structured, standardized, and maintainable code documentation directly within their projects.

By generating human-readable HTML documentation automatically, it makes understanding and maintaining PHP codebases easier for teams of any size.