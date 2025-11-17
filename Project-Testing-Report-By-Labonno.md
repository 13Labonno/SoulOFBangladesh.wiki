# 🧪 Software Testing Report – *Soul of Bangladesh*

**Project:** Soul of Bangladesh  
**Architecture:** MVC (Model–View–Controller)  
**Testing Types Used:** Unit Testing, Integration Testing  

---

## 🏁 Introduction

To ensure **Soul of Bangladesh** is stable, modular, and user-ready, two structured testing methods were applied.

To keep the workflow clean and industry-aligned, one dedicated tool per test type was used instead of multiple overlapping frameworks.

---

## 🧰 Tools Selected

| **Testing Type**      | **Tool Chosen** | **Purpose**                                                                 |
|-----------------------|-----------------|-----------------------------------------------------------------------------|
| Unit Testing          | PHPUnit         | Test individual components like controllers, models, functions             |
| Integration Testing   | Codeception     | Test full system flows (DB, API, forms, login, UI behavior, modules working together) |

---

## ⚙️ Why These Tools?

### ✅ Why PHPUnit for Unit Testing?

1. Industry standard for PHP apps  
2. Perfectly fits MVC component testing  
3. Supports mock objects  
4. Fast, lightweight, and automation-friendly  

### 🔄 Why Codeception for Integration Testing?

1. Built specifically for integration & system testing  
2. Can test DB, APIs, UI, Forms, Auth together  
3. Simulates real user behavior  
4. Has database verification built-in  
5. Best choice when modules must communicate properly  

---

## 🔍 What Was Tested

### 🧩 Unit Testing (PHPUnit)

| **Component**     | **Purpose**                  |
|-------------------|-----------------------------|
| Controllers       | Validate request handling   |
| Models            | Ensure correct DB queries   |
| Helper functions  | Validate logic & return values |
| Form validation   | Check input processing      |

### 🔗 Integration Testing (Codeception)

| **Scenario**         | **Test Goal**                          |
|----------------------|----------------------------------------|
| Login → Dashboard    | Correct authentication flow            |
| Story Submission     | Save to DB & reflect on UI             |
| Comments & Reactions | Multi-module interaction               |
| Admin Panel          | Restricted actions & DB updates        |
| Full request cycles  | Controller → Model → DB → Response     |

---

## 📁 Project Testing Folder Structure

![Project Testing Folder Structure](https://github.com/user-attachments/assets/402d11f7-a57c-4693-9638-1d18b8244faf)

---

## 🧪 Sample Test Cases

### PHPUnit – Unit Test Example

**Testing model data insertion**

```php
use PHPUnit\Framework\TestCase;
use App\Models\StoryModel;

class StoryTest extends TestCase {
    public function testStoryInsert() {
        $story = new StoryModel();
        $result = $story->addStory("Liberation War", "This is a historic story");

        $this->assertTrue($result);
    }
}
