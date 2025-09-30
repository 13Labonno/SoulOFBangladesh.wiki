This looks like you want to put the content of the PDF document into a GitHub Wiki page using **Markdown** formatting.

Based on the structure shown in the image and the content of the PDF, here is the Markdown you can copy and paste into your GitHub Wiki page. I've ensured headings and lists align with the provided structure and content.

````markdown
# Coding Standard

[cite_start]**Course Code: ICE-4102** [cite: 2]
[cite_start]**Course Title: Software Testing and Maintenance Lab** [cite: 2]

---

## Submitted by
[cite_start]**Group-04** [cite: 4]

## Submitted to
* **Dr. [cite_start]Md. Musfique Anwar,** Professor, CSE, JU [cite: 6]
* **Md. [cite_start]Sazzadul Islam Prottasha,** Lecturer, ICT, BUP [cite: 6]

[cite_start]**Department:** Information and Communication Technology [cite: 9]
[cite_start]**Institution:** Bangladesh University of Professionals, Dhaka [cite: 9, 10]

---

## 1. Abstract

[cite_start]This report presents the coding standards applied in the development of the project, covering **PHP, HTML, CSS, JavaScript, and SQL**[cite: 17]. [cite_start]The focus of these standards is to ensure that the code is **readable, maintainable, consistent, and secure**[cite: 18].

[cite_start]The document explains the conventions followed for variable naming, functions, classes, files, HTML classes and IDs, CSS styling, JavaScript practices, and database structure[cite: 19]. [cite_start]It also covers commenting practices, formatting, indentation, error handling, security measures such as input validation, SQL injection prevention, password hashing, session management, and access control[cite: 20].

[cite_start]By adhering to these standards, the project ensures high-quality, maintainable code, promotes collaboration among developers, and reduces potential security risks[cite: 21]. [cite_start]Examples of properly structured and documented code are included to demonstrate compliance with the standards[cite: 22].

---

## 2. OBJECTIVE

[cite_start]The main objectives of this task are: [cite: 26]
* [cite_start]To understand and apply coding standards for PHP, HTML, CSS, JavaScript, and SQL[cite: 27].
* [cite_start]To ensure code readability, maintainability, and consistency across the project[cite: 28].
* [cite_start]To practice proper naming conventions for variables, functions, classes, files, and database objects[cite: 29].
* [cite_start]To implement security best practices in coding, including input validation, SQL injection prevention, and secure session handling[cite: 30].
* [cite_start]To improve collaboration among developers through consistent code structure and documentation[cite: 31].

### Expected Outcomes:

[cite_start]By the end of this task, participants are expected to: [cite: 33]
* [cite_start]Write **clean, readable, and maintainable code** following the defined coding standards[cite: 34].
* [cite_start]Apply **consistent naming conventions** across all code components and database objects[cite: 35].
* [cite_start]Ensure **secure coding practices** are implemented in PHP, HTML, JavaScript, and SQL[cite: 36].
* [cite_start]Produce **well-documented code** with comments, structured formatting, and modular design[cite: 37].
* [cite_start]Collaborate effectively on the project with reduced errors and easier debugging[cite: 38].

---

## 3. CODING STANDARDS

### Introduction

[cite_start]Coding standards are a set of guidelines that ensure code is readable, maintainable, and consistent across a project[cite: 43]. [cite_start]These standards improve collaboration, reduce errors, enhance security, and simplify maintenance[cite: 44]. [cite_start]This project applies standards to **PHP, HTML, CSS, JavaScript, SQL**, and overall project structure[cite: 45].

---

### 1. HTML Standards

* [cite_start]**Semantic Structure:** Use semantic tags like `<header>`, `<section>`, `<footer>` for better readability and accessibility[cite: 47].
* [cite_start]**Class Naming:** Use **kebab-case** for CSS classes[cite: 48].
* [cite_start]**ID Naming:** Use **camelCase** for unique element identifiers (usually JS hooks)[cite: 49].
* [cite_start]**Attributes:** Include `alt` for images and descriptive `name` for form inputs[cite: 50].
* [cite_start]**Accessibility:** Use ARIA attributes like `role` and `aria-label` where necessary[cite: 51].
* [cite_start]**Forms:** Use proper input types, `required`, and `pattern` for client-side validation[cite: 52].
* [cite_start]**Meta tags:** Proper `charset` and `viewport` in `<head>` for responsive design[cite: 53].

**Example:**
```html
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<div id="adBanner" class="ad-banner" role="region" aria-label="Advertising Banner">
    <span class="ad-close" onclick="closeAd()">&times;</span>
    <a href="handmade/index.html" target="_blank" class="ad-link">
        <img id="adImage" src="images/destination/ad.jpg" alt="Advertisement Image">
    </a>
</div>
````

-----

### 2\. CSS Standards

  * [cite\_start]**Classes:** **kebab-case** (e.g., `info-box`, `read-more-btn`)[cite: 65].
  * [cite\_start]**IDs:** **camelCase** for unique elements[cite: 66].
  * [cite\_start]**Indentation:** 2 spaces[cite: 67].
  * [cite\_start]Avoid inline styles; use classes[cite: 68].
  * [cite\_start]Use **CSS variables** for colors, fonts, and spacing[cite: 69].
  * [cite\_start]**Responsive design** with mobile-first media queries[cite: 70].
  * [cite\_start]Comment sections for clarity and maintainability[cite: 71].

**Example:**

```css
:root {
    --primary-color: #2344f19a;
    --secondary-color: #fff;
    --font-size-base: 16px;
}
.signup-op a {
    text-decoration: none;
    border: 2px solid #000;
    background-color: var(--primary-color);
    padding: 8px 20px;
    color: black;
    transition: 0.8s ease;
}
.signup-op a:hover {
    background-color: var(--secondary-color);
}
@media (max-width: 768px) {
    .ad-banner { display: none; }
}
```

-----

### 3\. JavaScript Standards

  * [cite\_start]**Variables and functions:** **camelCase**[cite: 95].
  * [cite\_start]**Constants:** **UPPERCASE**[cite: 96].
  * [cite\_start]Use **ES6+ features**: `let`, `const`, arrow functions, template literals[cite: 97].
  * [cite\_start]**Encapsulate logic** in `window.onload` or IIFE to avoid global scope pollution[cite: 98].
  * [cite\_start]**Event delegation** preferred for multiple elements[cite: 99].
  * [cite\_start]**Error handling** using `try-catch`[cite: 100].
  * [cite\_start]**Modular JS:** separate files per component[cite: 101].

**Example:**

```javascript
window.onload = function () {
    const adImages = ["images/ad1.jpg", "images/ad2.jpg"];
    let currentAdIndex = 0;
    const adImageElement = document.getElementById("adImage");

    const changeAd = () => {
        currentAdIndex = (currentAdIndex + 1) % adImages.length;
        adImageElement.src = adImages[currentAdIndex];
    }

    const adInterval = setInterval(changeAd, 3000);

    window.closeAd = () => {
        document.getElementById("adBanner").style.display = "none";
        clearInterval(adInterval);
    };
};
```

-----

### 4\. PHP Standards

  * [cite\_start]**Variables:** **snake\_case** (`$user_id`, `$total_products`)[cite: 120].
  * [cite\_start]**Functions:** **camelCase** (`loginUser()`, `addToCart()`)[cite: 121].
  * [cite\_start]**Classes:** **PascalCase** (`UserController`)[cite: 122].
  * [cite\_start]**Files:** **lowercase with underscores** (`connect.php`, `user_header.php`)[cite: 123].
  * [cite\_start]**Strict typing** enabled (`declare(strict_types=1);`)[cite: 124].
  * [cite\_start]Use `require_once` for critical includes[cite: 125].
  * [cite\_start]**Input validation** with `filter_input()` and sanitization[cite: 126].
  * [cite\_start]Error reporting set differently for development vs. production[cite: 127].

**Example:**

```php
declare(strict_types=1);
// Password hashing and prepared statement
$passwordHash = password_hash($password, PASSWORD_BCRYPT);
$stmt = $conn->prepare("INSERT INTO users (name, email, password) VALUES (?, ?, ?)");
$stmt->execute([$name, $email, $passwordHash]);

// Input sanitization
$name = filter_input(INPUT_POST, 'name', FILTER_SANITIZE_STRING);
```

-----

### 5\. Database Standards

  * [cite\_start]**Table and column names:** **snake\_case**[cite: 139].
  * [cite\_start]**Primary keys:** auto-increment integers[cite: 140].
  * [cite\_start]**SQL keywords** **uppercase**, columns/tables lowercase[cite: 142].
  * [cite\_start]**Foreign keys** for table relationships[cite: 143].
  * [cite\_start]**Indexing** for performance optimization[cite: 144].
  * [cite\_start]**Character set:** `utf8mb4`[cite: 145].
  * [cite\_start]**Auto timestamps:** `created_at`, `updated_at`[cite: 146].
  * [cite\_start]Use **prepared statements** for all queries[cite: 147].

**Example:**

```sql
CREATE TABLE `products` (
    `id` INT(100) NOT NULL AUTO_INCREMENT,
    `name` VARCHAR(100) NOT NULL,
    `details` VARCHAR(500) NOT NULL,
    `price` INT(10) NOT NULL,
    `image_01` VARCHAR(100) NOT NULL,
    `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE `orders` (
    order_id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    total DECIMAL(10,2) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users (id)
);
```

-----

### 6\. Security Practices

  * [cite\_start]**Input Validation:** Sanitize and validate using `htmlspecialchars()`, `strip_tags()`, and `filter_input()`[cite: 167].
  * [cite\_start]**SQL Injection Prevention:** **Prepared statements** and parameterized queries for all database interactions[cite: 168].
  * [cite\_start]**XSS Prevention:** **Escape dynamic content** output with `htmlspecialchars()`[cite: 169].
  * [cite\_start]**CSRF Protection:** Include **CSRF tokens** in all critical forms and verify them server-side[cite: 173, 174].
  * [cite\_start]**Password Security:** **Hash passwords** using `password_hash()` (BCRYPT) and verify using `password_verify()`[cite: 175, 176].
  * [cite\_start]**Session Management:** Secure session initialization with `session_start()`, **regenerate session ID** on login, and destroy sessions on logout[cite: 177].
  * [cite\_start]**Access Control:** **Role-based access restrictions** for sensitive pages (admin dashboard, user management)[cite: 178].
  * [cite\_start]**HTTPS:** Use HTTPS protocol to encrypt data in transit[cite: 179].
  * [cite\_start]**Error Handling:** Avoid exposing internal error messages; log errors securely[cite: 180].

**Example:**

```php
// Input sanitization
$comment = htmlspecialchars(strip_tags($_POST['comment']));

// SQL Injection Prevention
$stmt = $conn->prepare("SELECT * FROM users WHERE email=?");
$stmt->execute([$email]);

// CSRF token check
if ($_POST['csrf_token'] !== $_SESSION['csrf_token']) {
    die("Invalid CSRF token.");
}

// Password hash verification
if (password_verify($password, $storedHash)) { /* ... successful login ... */ }

// Secure session
session_start();
session_regenerate_id(true);
```

-----

### 7\. Project Structure and Version Control

#### Folder Structure:

```
/assets
    /css
    /js
    /images
/components
    header.php
    footer.php
    user_header.php
    connect.php
/pages
    home.php
    products.php
    cart.php
    login.php
/config
    config.php
/vendor
index.php
README.md
```

#### Version Control (Git):

  * [cite\_start]**Git branches:** `main` (production), `dev` (development), `feature/xyz`[cite: 197].
  * [cite\_start]**Commit messages:** `feat`, `fix`, `docs`, `refactor`, `chore`[cite: 197].
  * [cite\_start]Follow GitHub workflow for pull requests and code reviews[cite: 197].

-----

## 4\. CONCLUSIONS

[cite\_start]Adhering to coding standards ensures our project is **readable, maintainable, and secure**[cite: 200]. [cite\_start]Consistent naming, modular code, and proper project structure make collaboration easier, reduce errors, and simplify future updates[cite: 201]. [cite\_start]Security best practices protect user data, while standardized workflows support scalability and high-quality development[cite: 202]. [cite\_start]Following these guidelines lays a strong foundation for clean, professional code[cite: 203].

-----

## References

1.  [cite\_start]PSR-12: Extended Coding Style Guide. https://www.php-fig.org/psr/psr-12/ [cite: 198]
2.  [cite\_start]W3C HTML & CSS Guidelines. https://www.google.com/search?q=https://www.w3.org/standards/webdesign/htmlcss [cite: 198]
3.  [cite\_start]JavaScript Style Guide (Airbnb). https://github.com/airbnb/javascript [cite: 199]
4.  [cite\_start]MySQL Naming Conventions. https://dev.mysql.com/doc/ [cite: 199]

<!-- end list -->

```
```