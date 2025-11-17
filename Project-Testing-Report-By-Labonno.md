# 🧪 Software Testing Report – Soul of Bangladesh

Project: Soul of Bangladesh
Architecture: MVC (Model–View–Controller)
Testing Types Used: Unit Testing, Integration Testing

------------------------------------------------------------

Introduction:
To ensure Soul of Bangladesh is stable, modular, and user-ready, two structured testing methods were applied.
One dedicated tool per test type was used to keep workflow clean and industry aligned.

------------------------------------------------------------

Tools Selected:

Unit Testing:
- Tool: PHPUnit
- Purpose: Test individual components like controllers, models, functions

Integration Testing:
- Tool: Codeception
- Purpose: Test full system flows (DB, API, forms, login, UI behavior, modules together)

------------------------------------------------------------

Why These Tools?

Why PHPUnit?
1. Industry standard for PHP apps
2. Fits MVC component testing
3. Supports mock objects
4. Fast, lightweight, automation-friendly

Why Codeception?
1. Built for integration & system testing
2. Can test DB, APIs, UI, Forms, Auth
3. Simulates real user behavior
4. Has database verification built-in
5. Ensures module communication works

------------------------------------------------------------

What Was Tested

Unit Testing (PHPUnit):
- Controllers: Validate request handling
- Models: Ensure correct DB queries
- Helper functions: Validate logic & return values
- Form validation: Input processing

Integration Testing (Codeception):
- Login → Dashboard: Authentication flow
- Story Submission: Save to DB & show on UI
- Comments & Reactions: Multi-module interaction
- Admin Panel: Restricted actions, DB updates
- Full request cycles: Controller → Model → DB → Response

------------------------------------------------------------

Project Testing Folder Structure:

SoulOfBangladesh/
├── tests/
│   ├── Unit/                # PHPUnit tests
│   │   └── StoryTest.php
│   ├── Integration/         # Codeception tests
│   │   └── StoryCest.php
├── vendor/
├── app/
├── public/
├── codeception.yml
└── phpunit.xml

------------------------------------------------------------

Sample Test Cases

PHPUnit – Unit Test Example:

use PHPUnit\Framework\TestCase;
use App\Models\StoryModel;

class StoryTest extends TestCase {
    public function testStoryInsert() {
        $story = new StoryModel();
        $result = $story->addStory("Liberation War", "This is a historic story");
        $this->assertTrue($result);
    }
}

------------------------------------------------------------

Codeception – Integration Test Example:

class StoryCest {
    public function submitStoryTest(IntegrationTester $I) {
        $I->amOnPage('/submit-story');
        $I->fillField('title', 'Language Movement 1952');
        $I->fillField('description', 'Historic moment for Bangladesh');
        $I->click('Submit');
        $I->seeInDatabase('stories', [
            'title' => 'Language Movement 1952'
        ]);
        $I->see('Story Submitted Successfully');
    }
}

------------------------------------------------------------

Commands to Run Tests:

PHPUnit:
./vendor/bin/phpunit tests/Unit

Codeception:
./vendor/bin/codecept run integration

------------------------------------------------------------

Benefits Achieved:

- Bug-free components: No broken models/controllers
- Stable workflows: Smooth login, posts, admin actions
- Secure DB: Clean validated data
- Real-world simulation: Behaves like real users
- Scalable codebase: Easy feature expansion

------------------------------------------------------------

Conclusion:

PHPUnit → Verifies isolated components  
Codeception → Validates full system behavior  

Project reaches:
- Higher stability
- Better security
- Scalable architecture
- Real user flow validation
- Production-ready confidence
