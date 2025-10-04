![PHPDocumentor Logo](https://symfony.com/uploads/projects/phpdocumentor.png)
# PHPDocumentor Documentation  
PHPDoc  

---

## Introduction  

### 1. What is phpDocumentor?  
phpDocumentor is a documentation generator for PHP. It allows developers to write **structured comments (DocBlocks)** directly in their code to describe classes, methods, functions, properties, and files.  

From these comments, phpDocumentor automatically generates clean, formatted documentation (usually in HTML) that explains the codebase and how to use it.  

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


