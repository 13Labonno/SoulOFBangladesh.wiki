# Coding Standard  

**Course Code:** ICE-4102  
**Course Title:** Software Testing and Maintenance Lab  

---

###  Submitted by  
**Group-04**  

###  Submitted to  
- Dr. Md. Musfique Anwar, Professor, CSE, JU  
- Md. Sazzadul Islam Prottasha, Lecturer, ICT, BUP  

---

**Department:** Information and Communication Technology  
**Institution:** Bangladesh University of Professionals, Dhaka  

---

## 1. Abstract  

This report presents the coding standards applied in the development of the project,
covering PHP, HTML, CSS, JavaScript, and SQL. The focus of these standards is to
ensure that the code is readable, maintainable, consistent, and secure.  

The document explains the conventions followed for variable naming, functions, classes,
files, HTML classes and IDs, CSS styling, JavaScript practices, and database structure.  

It also covers commenting practices, formatting, indentation, error handling, security
measures such as input validation, SQL injection prevention, password hashing, session
management, and access control.  

By adhering to these standards, the project ensures high-quality, maintainable code, promotes
collaboration among developers, and reduces potential security risks. Examples
of properly structured and documented code are included to demonstrate compliance
with the standards. 

 
---

## 2. OBJECTIVE  

The main objectives of this task are:  

• To understand and apply coding standards for PHP, HTML, CSS,  
JavaScript, and SQL.  

• To ensure code readability, maintainability, and consistency across the  
project.  

• To practice proper naming conventions for variables, functions, classes,  
files, and database objects.  

• To implement security best practices in coding, including input validation,  
SQL injection prevention, and secure session handling.  

• To improve collaboration among developers through consistent code  
structure and documentation.  

---

### Expected Outcomes:  

By the end of this task, participants are expected to:  

• Write clean, readable, and maintainable code following the defined  
coding standards.  

• Apply consistent naming conventions across all code components and  
database objects.  

• Ensure secure coding practices are implemented in PHP, HTML, JavaScript,  
and SQL.  

• Produce well-documented code with comments, structured formatting,  
and modular design.  

• Collaborate effectively on the project with reduced errors and easier  
debugging.  


---
## 3. CODING STANDARDS  

### Introduction  
Coding standards are a set of guidelines that ensure code is readable, maintainable,  
and consistent across a project. These standards improve collaboration, reduce errors,  
enhance security, and simplify maintenance. This project applies standards to PHP,  
HTML, CSS, JavaScript, SQL, and overall project structure.  

---

### 1. HTML Standards

* **Semantic Structure:** Use semantic tags like `<header>`, `<section>`, `<footer>` for better readability and accessibility[cite: 47].
* **Class Naming:** Use **kebab-case** for CSS classes[cite: 48].
* **ID Naming:** Use **camelCase** for unique element identifiers (usually JS hooks)[cite: 49].
* **Attributes:** Include `alt` for images and descriptive `name` for form inputs[cite: 50].
* **Accessibility:** Use ARIA attributes like `role` and `aria-label` where necessary[cite: 51].
* **Forms:** Use proper input types, `required`, and `pattern` for client-side validation[cite: 52].
* **Meta tags:** Proper `charset` and `viewport` in `<head>` for responsive design[cite: 53].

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

