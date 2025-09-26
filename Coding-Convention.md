# **Coding Conventions**

## **1. Consistency**
Adopt **PascalCase** across the entire codebase to ensure clarity and uniformity.  
Follow consistent standards in naming, indentation, and overall structure in **PHP, HTML, CSS, JavaScript, and SQL**.

---

## **2. Naming Conventions**

- **Variables (PHP and JavaScript):**  
  Use PascalCase for variable names. Ensure names are descriptive and meaningful.  
  ```php
  let UserName = "Oishy";
  $UserAge = 22;





## **1. Functions and Methods**
 Use **PascalCase**, each word starting capitalized.  
 Function names must clearly describe their action.  

```php
function GetUserProfile() { ... }



## **Classes:**

class UserProfile { ... }


## **Database Tables and Columns (MySQL):**

CREATE TABLE UserProfile (
    UserId INT PRIMARY KEY,
    UserName VARCHAR(100)
);


## **Files and Directories:**

/ProjectRoot/UserController.php
/Assets/UserProfile.js

## **3. Comments and Documentation**

PHP DocBlocks:

/**
 * Get user profile by ID.
 * @param int $UserId
 * @return array
 */
function GetUserProfile($UserId) { ... }


## **Inline Comments:**

let Total = Price * Quantity; // Calculate total price

4. HTML Format

IDs and Classes (PascalCase):

<div id="MainContainer" class="HeaderSection"></div>

5. CSS Format

Selectors:

.HeaderSection {
    background-color: #f4f4f4;
}

6. Exception Handling

Use try-catch for graceful error handling.

try {
    $db->query("SELECT * FROM UserProfile");
} catch (Exception $e) {
    echo "Error: " . $e->getMessage();
}

7. Routing in PHP
$router->get('/GetUserProfile', 'UserController@GetUserProfile');

8. Indentation

Use 4 spaces per level, no tabs.

if ($UserAge > 18) {
    echo "Adult";
}

9. Maximum Line Length and Line Breaks

Max 79 characters per line.

Break lines before operators.

let result = longFunctionName(param1, param2, param3,
    param4, param5);

10. Blank Lines

Two blank lines before class definitions.

One blank line between methods.

class UserProfile {

    function GetUser() { ... }

    function SaveUser() { ... }
}

11. Whitespace in Expressions

❌ Wrong:

if( x==y ){ ... }


✅ Correct:

if (x == y) { ... }

12. Documentation Strings

Public methods require docstrings.

/**
 * Add two numbers
 * @param {int} a
 * @param {int} b
 * @return {int}
 */
function AddNumbers(a, b) {
    return a + b;
}

13. Comments

Comments must be meaningful and updated.

// Fetch user data by email for authentication

14. JavaScript Guidelines

Use const or let, never var.

Space after if, for, etc.

if (isLoggedIn) {
    console.log("Welcome!");
}

15. PHP Guidelines

Always use <?php tag.

Prefer echo for output.

<?php
echo "Hello, World!";
?>

16. HTML Guidelines

PascalCase for IDs and classes.

Attributes in lowercase.

<section id="MainSection" class="ContentBlock"></section>

17. CSS Guidelines

PascalCase for classes and IDs.

Use BEM convention.

.Button--Primary {
    background: blue;
}

18. MySQL Guidelines

PascalCase for tables & columns.

Use explicit joins.

SELECT UserProfile.UserName, Orders.OrderId
FROM UserProfile
INNER JOIN Orders ON UserProfile.UserId = Orders.UserId
LIMIT 10 OFFSET 0;
