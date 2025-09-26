# Coding Standards
## 1. Consistency
Adopting a uniform PascalCase naming convention enhances clarity and consistency throughout the codebase. All developers should follow the same standards for naming, indentation, and overall structure across PHP, HTML, CSS, JavaScript, and SQL to ensure clean, maintainable code.
## 2. Naming Conventions
### Variables (PHP and JavaScript)
Use PascalCase for all variable names. Choose descriptive and meaningful names.

JavaScript Example:
```html
let FirstName = "Charlie";
let LastName = "Morningstar";
```
PHP Example:
```php
$MinimumAttendancePercentage = 75;
```
### Functions and Methods
Functions and methods must be named using PascalCase, where each word starts with a capital letter. The name should clearly indicate the action being performed.

Example:
```
function GetUserData() {
    // function code
}
```
### Classes
Use PascalCase for class names.

Example:
```
class UserData {
    // class code
}
```
### Database Tables and Columns (MySQL)
Use PascalCase for table and column names.

Example:
```sql
CREATE TABLE DownyReport (
    ReportId INT PRIMARY KEY AUTO_INCREMENT,
    BrideName VARCHAR(100) NOT NULL,
    GroomName VARCHAR(100) NOT NULL,
    ReportDate DATE NOT NULL,
    Description TEXT,
    Amount DECIMAL(10,2),
    CreatedAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```
### Files and Directories
Use PascalCase for all file and directory names.

Example Project Structure:
```text
ProjectRoot/
├── HealthMonitoring/
│   ├── DatabaseConfig.php
│   ├── UtilityFunctions.php
│   ├── PatientRecords.php
│   └── HealthReports.php
├── Education/
│   ├── DatabaseConfig.php
│   ├── UtilityFunctions.php
│   ├── StudentProfile.php
│   └── CourseManager.php
├── Security/
│   ├── DatabaseConfig.php
│   ├── UtilityFunctions.php
│   ├── LoginHandler.php
│   └── UserProfile.php
├── Css/
│   └── MainStyles.css
└── Js/
    ├── AttendanceScript.js
    ├── HealthScript.js
    ├── EducationScript.js
    └── SecurityScript.js
```
## 3. Comments and Documentation
### PHP DocBlocks
All functions, classes, and methods must include DocBlocks. The documentation should use PascalCase naming and clearly outline the purpose, parameters, and return values.

Example:
```php
/**
 * Class DatabaseConfig
 *
 * Handles the configuration and connection for the database.
 * Provides a reusable connection instance for other modules.
 *
 * @package HealthMonitoring|Education|Security
 */
class DatabaseConfig {
    /**
     * Create and return a database connection.
     *
     * @return PDO Returns a PDO database connection instance.
     */
    public function GetConnection() {
        // connection logic
    }
}
```
### Inline Comments
Use comments to explain complex logic.

Example:
```js
// Function to check if woman is eligible for vaccine
function IsEligibleForVaccine(age, isPregnant) {
    // Women over 18 are generally eligible
    if (age < 18) return false; // Not eligible if under 18

    // Certain vaccines may be restricted during pregnancy
    if (isPregnant) return false; // Not eligible if currently pregnant

    return true; // Eligible otherwise
}
```
## 4. HTML Format
Use PascalCase for HTML element IDs and class names.

Example:
```html
<div id="VaccinationForm" class="FormContainer">
    <!-- form content -->
</div>
```
## 5. CSS Format
Use PascalCase for all CSS selectors.

Example:
```css
#VaccinationForm {
    max-width: 300px;
    margin: 20px auto;
    padding: 15px;
    border: 1px solid #ffc0cb;
    border-radius: 10px;
    background-color: #ffffff;
    font-family: Arial, sans-serif;
}
```
## 6. Exception Handling
Use try-catch blocks to handle exceptions gracefully.

Example:
```php
try {
    $fullName = "Ayesha Rahman";
    $Age = 25;
    $IsPregnant = false;

    $Result = RegisterVaccination($fullName, $Age, $IsPregnant);
    echo $Result;
} catch (VaccinationException $Ex) {
    $Ex->DisplayError();
}
```
## 7. Routing in PHP
Use PascalCase for routing endpoints.

Example:
```php
$RequestUrl = $_SERVER['REQUEST_URI'];

switch ($RequestUrl) {
    case '/RegisterVaccination':
        RegisterVaccinationPage();
        break;
    case '/SubmitVaccination':
        SubmitVaccinationForm();
        break;
    default:
        ShowNotFoundPage();
        break;
}
```
# References

- [PHP Tutorial](https://www.w3schools.com/php/)
- [HTML Tutorial](https://www.w3schools.com/html/)
- [JavaScript Tutorial](https://www.w3schools.com/js/)