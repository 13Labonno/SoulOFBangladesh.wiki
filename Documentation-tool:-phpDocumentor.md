= PHPDocumentor Documentation =
[[File:https://symfony.com/uploads/projects/phpdocumentor.png|center|300px]]
''PHPDoc''

----

== 1. Introduction ==

=== 1.1 What is phpDocumentor? ===
'''phpDocumentor''' is a documentation generator for PHP.  
It allows developers to write '''structured comments (DocBlocks)''' directly in their code to describe classes, methods, functions, properties, and files.

From these comments, phpDocumentor automatically generates clean, formatted documentation (usually in HTML) that explains the codebase and how to use it.

It also integrates with many IDEs, providing '''autocompletion, inline hints, and quick navigation''' based on PHPDoc annotations.

In short, phpDocumentor makes PHP code easier to understand, maintain, and share by turning DocBlock annotations into professional documentation.

----

== 2. Basic Syntax ==

PHPDoc comments start with <code>/**</code> and end with <code>*/</code>.  
Inside, you can add a description and optional tags.

==== Example: Simple DocBlock ====
<syntaxhighlight lang="php">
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
</syntaxhighlight>

----

== 3. phpDocumentor Tags and Their Meaning ==

; @param : Documents a function or method parameter (type, name, description)
; @return : Describes the return value and type of a function or method
; @var : Declares the type of a variable or class property
; @example : Links to or provides a usage example of the documented code
; @see : References related code, classes, or external documentation
; @author : States the author of the file, class, or code element
; @version : Indicates the version of the element or package
; @since : Specifies when an element was introduced
; @deprecated : Marks code as outdated and may suggest an alternative
; @throws : Documents exceptions that a method or function may throw
; @license : Provides licensing information for the code
; @file : Describes the overall purpose of a file
; @constant : Documents a class constant or global constant
; @readonly : Marks a property as read-only
; @private : Indicates a method or property is private
; @protected : Indicates a method or property is protected
; @public : Explicitly marks something as public
; @class : Defines a class
; @interface : Defines an interface
; @trait : Defines a trait
; @extends : Indicates that a class inherits from another class
; @implements : States that a class implements an interface
; @uses : Declares that a class, method, or property uses another element
; @method : Documents magic or dynamically defined methods
; @property : Documents dynamic or magic properties
; @package : Groups related elements into a package
; @subpackage : Defines a subpackage within a package
; @category : Categorizes classes or functions into a group
; @internal : Marks code as internal-only (hidden from public docs)
; @ignore : Excludes an element from the generated documentation
; @tutorial : Links to a tutorial or learning resource

----

== 4. Installation ==

There are three recommended ways to start using phpDocumentor:

# Pull the pre-built '''Docker image''' (recommended)
# Use '''Phive''' to install phpDocumentor as a dependency in your project
# Download the '''PHAR''' file and place it wherever you prefer

Which method you use depends on whether you want to use Docker or include phpDocumentor directly in your project’s setup.

=== 4.1 System Requirements ===
If you are using the official Docker container or GitHub Action, you can skip this section.

Otherwise, phpDocumentor requires:
* PHP 8.1.2 or higher
* The mbstring PHP extension
* PlantUML (optional)

----

=== 4.2 Stand-alone, Using Docker ===
The easiest method, if you have Docker installed, is to use the official phpDocumentor Docker image.  
All dependencies come pre-installed, so you don’t need to install anything locally.

<syntaxhighlight lang="bash">
$ docker run --rm -v "$(pwd):/data" "phpdoc/phpdoc:3"
</syntaxhighlight>

You can also create a command alias for convenience:

<syntaxhighlight lang="bash">
$ alias phpdoc="docker run --rm -v '$(pwd):/data' phpdoc/phpdoc:3"
</syntaxhighlight>

After that, you can simply call <code>phpdoc</code> from any location.

----

=== 4.3 As a Dependency, Using Phive ===
If you have '''Phive''' globally installed, run:

<syntaxhighlight lang="bash">
$ phive install phpDocumentor
</syntaxhighlight>

Once installed, phpDocumentor can be executed directly.  
For more details, visit the [https://phar.io/ Phive website].

----

=== 4.4 As a Dependency, Using Composer ===
If you’re using '''Composer''', you can add phpDocumentor as a dependency in your project:

<syntaxhighlight lang="bash">
$ composer require phpdocumentor/shim
</syntaxhighlight>

This installs a shim package that automatically downloads the latest version of phpDocumentor.  
You can then run:

<syntaxhighlight lang="bash">
$ vendor/bin/phpdoc run -d . -t docs/api
</syntaxhighlight>

----

=== 4.5 Stand-alone, Downloading a PHAR ===
You can download the latest PHAR file directly from:
* [https://phpdoc.org/phpDocumentor.phar phpdoc.org/phpDocumentor.phar]
* Or a specific version from [https://github.com/phpDocumentor/phpDocumentor/releases GitHub Releases]

Run phpDocumentor with:

<syntaxhighlight lang="bash">
$ php phpDocumentor.phar run -d . -t docs/api
</syntaxhighlight>

Or make it executable (macOS / Linux):

<syntaxhighlight lang="bash">
$ chmod +x phpDocumentor.phar
$ mv phpDocumentor.phar /usr/local/bin/phpDocumentor
</syntaxhighlight>

After that, you can run it globally:

<syntaxhighlight lang="bash">
$ phpDocumentor run -d . -t docs/api
</syntaxhighlight>

----

== 5. References ==
* [https://www.phpdoc.org phpDocumentor Official Website]
* [https://docs.phpdoc.org phpDocumentor Documentation]
* [https://github.com/phpDocumentor/phpDocumentor GitHub Repository]
