# Sprint 1 Planning Document – Soul of Bangladesh
<img width="926" height="542" alt="sprint1" src="https://github.com/user-attachments/assets/fc84bcfc-2988-494d-a079-bfa9fb2df406" />


**Sprint Duration:** 01 Oct 2025 – 14 Oct 2025  
**Prepared by:** MST. Labonno Rahman Oishy & Team  

**Team Members:**
<ol type="1">
<li>Ameer Sohail Aurnab (2254901011)</li>
<li>Sunehra Tabassum (2254901047)</li>
<li>Rabeya Islam Rima (2254901055)</li>
<li>Nasrat Jahan (2254901061)</li>
<li>MST. Labonno Rahman Oishy (2254901107)</li>
</ol>

**Project Management Tool:** All Sprint 1 backlogs and tasks are tracked in Jira:  
https://nasratj35.atlassian.net/jira/software/projects/SOUL/boards/70/backlog

---

## 1. Sprint Goal

The primary objective of Sprint 1 is to implement the core user access system, including registration, login, password recovery, and basic content management features, along with the initial dashboard and navigation. This sprint lays the foundation for the MVP (Minimum Viable Product) of the "Soul of Bangladesh" platform.

---

## 2. Sprint Backlog

### 2.1 User Access & System Management

#### User Story 1: User Registration
**Description:** New users can register securely using email and name.  
**Priority:** High  

**Tasks:**
<ol type="a">
<li>Build registration form with email & name validation – Assigned to Rabeya Islam Rima – Deadline: 05 Oct 2025</li>
<li>Connect to database for account creation – Assigned to Ameer Sohail Aurnab – Deadline: 06 Oct 2025</li>
<li>Implement email verification workflow – Assigned to MST. Labonno Rahman Oishy – Deadline: 08 Oct 2025</li>
<li>Display confirmation/error messages – Assigned to Nasrat Jahan – Deadline: 08 Oct 2025</li>
</ol>

#### User Story 2: User Login
**Description:** Users can log in securely using email and password.  
**Priority:** High  

**Tasks:**
<ol type="a">
<li>Build login form with validation – Assigned to Rabeya Islam Rima – Deadline: 06 Oct 2025</li>
<li>Validate credentials against the database – Assigned to Ameer Sohail Aurnab – Deadline: 07 Oct 2025</li>
<li>Generate session tokens for logged-in users – Assigned to MST. Labonno Rahman Oishy – Deadline: 09 Oct 2025</li>
<li>Handle login failures (wrong password, account lockout) – Assigned to Nasrat Jahan – Deadline: 09 Oct 2025</li>
</ol>

#### User Story 3: Persistent Login
**Description:** Users remain logged in across sessions.  
**Priority:** Medium  

**Tasks:**
<ol type="a">
<li>Implement persistent cookies for sessions – Assigned to MST. Labonno Rahman Oishy – Deadline: 10 Oct 2025</li>
<li>Enable auto-login on future visits – Assigned to Rabeya Islam Rima – Deadline: 10 Oct 2025</li>
<li>Alert users of session conflicts or expiration – Assigned to Nasrat Jahan – Deadline: 11 Oct 2025</li>
</ol>

### 2.2 Password Recovery

#### User Story 4: Reset via Email
**Description:** Users can reset passwords through email verification.  
**Priority:** High  

**Tasks:**
<ol type="a">
<li>Create password reset request form – Assigned to Rabeya Islam Rima – Deadline: 07 Oct 2025</li>
<li>Send secure reset links via email – Assigned to MST. Labonno Rahman Oishy – Deadline: 08 Oct 2025</li>
<li>Validate and update new password – Assigned to Ameer Sohail Aurnab – Deadline: 09 Oct 2025</li>
<li>Display success/failure messages – Assigned to Nasrat Jahan – Deadline: 09 Oct 2025</li>
</ol>

#### User Story 5: Reset via Security Questions
**Description:** Users can recover passwords via pre-set security questions.  
**Priority:** Medium  

**Tasks:**
<ol type="a">
<li>Design security question verification workflow – Assigned to MST. Labonno Rahman Oishy – Deadline: 10 Oct 2025</li>
<li>Enable password reset on correct answers – Assigned to Ameer Sohail Aurnab – Deadline: 11 Oct 2025</li>
<li>Suggest alternative recovery methods for failed attempts – Assigned to Nasrat Jahan – Deadline: 11 Oct 2025</li>
</ol>

### 2.3 Content Management

#### User Story 6: View Magazine / Journal Content
**Description:** Users can read articles with multimedia content.  
**Priority:** High  

**Tasks:**
<ol type="a">
<li>Display articles with text, images, and videos – Assigned to Rabeya Islam Rima – Deadline: 09 Oct 2025</li>
<li>Enable commenting and feedback – Assigned to Nasrat Jahan – Deadline: 10 Oct 2025</li>
<li>Implement notification system for new articles – Assigned to MST. Labonno Rahman Oishy – Deadline: 11 Oct 2025</li>
<li>Handle broken or missing media gracefully – Assigned to Ameer Sohail Aurnab – Deadline: 11 Oct 2025</li>
</ol>

#### User Story 7: Admin Content Management
**Description:** Admins can create, edit, and delete articles.  
**Priority:** High  

**Tasks:**
<ol type="a">
<li>Develop admin content management interface – Assigned to MST. Labonno Rahman Oishy – Deadline: 10 Oct 2025</li>
<li>Implement input validation for articles – Assigned to Ameer Sohail Aurnab – Deadline: 11 Oct 2025</li>
<li>Reflect changes immediately to all users – Assigned to Nasrat Jahan – Deadline: 12 Oct 2025</li>
<li>Restrict unauthorized edits – Assigned to Rabeya Islam Rima – Deadline: 12 Oct 2025</li>
</ol>

### 2.4 Dashboard & Navigation

#### User Story 8: Dashboard Setup
**Description:** Initial dashboard for logged-in users showing main content categories.  
**Priority:** Medium  

**Tasks:**
<ol type="a">
<li>Design UI with categories: History, Culture, Festivals – Assigned to Rabeya Islam Rima – Deadline: 08 Oct 2025</li>
<li>Display user info and recent activity – Assigned to MST. Labonno Rahman Oishy – Deadline: 09 Oct 2025</li>
<li>Ensure responsive design for mobile & desktop – Assigned to Ameer Sohail Aurnab – Deadline: 10 Oct 2025</li>
</ol>

#### User Story 9: Navigation Between Categories
**Description:** Users can navigate smoothly between platform sections.  
**Priority:** Medium  

**Tasks:**
<ol type="a">
<li>Implement navigation menu and page routing – Assigned to Rabeya Islam Rima – Deadline: 09 Oct 2025</li>
<li>Highlight active section – Assigned to MST. Labonno Rahman Oishy – Deadline: 10 Oct 2025</li>
<li>Test usability on multiple devices – Assigned to Nasrat Jahan – Deadline: 11 Oct 2025</li>
</ol>

---

## 3. Definition of Done (DoD)

All user stories in Sprint 1 will be considered complete only if the following criteria are met:
<ol type="a">
<li>Code is reviewed and approved.</li>
<li>Functionality is tested successfully (unit & integration tests).</li>
<li>Documentation is updated (user guides, admin manuals).</li>
<li>Features are deployed on the test/staging environment.</li>
<li>All acceptance criteria for each user story are satisfied.</li>
</ol>

---

## 4. Acceptance Criteria

| User Story | Acceptance Criteria |
|------------|---------------------|
| User Registration | Users can register with valid email & name; verification email sent; errors displayed for invalid input or duplicates. |
| User Login | Users can log in with correct credentials; session token generated; errors displayed for invalid login. |
| Persistent Login | Users remain logged in; auto-login works; session conflicts handled. |
| Reset via Email | Users receive reset email; password update works; errors for unregistered email. |
| Reset via Security Questions | Correct answers allow password reset; incorrect answers shows alternative recovery. |
| View Magazine Content | Articles with multimedia displayed; feedback system works; notifications delivered. |
| Admin Content Management | Admins can create/edit/delete articles; updates reflect for all users; unauthorized edits blocked. |
| Dashboard Setup | Dashboard shows categories and user info; responsive layout. |
| Navigation | Navigation between sections is smooth; active section highlighted; usability confirmed on desktop & mobile. |

---

## 5. Responsibilities

### Product Owner (MST. Labonno Rahman Oishy)
Prioritize backlog, define sprint goal, approve deliverables.

### Scrum Master (Ameer Sohail Aurnab)
Facilitate sprint planning, remove blockers, ensure Scrum processes.

### Development Team:
<ol type="1">
<li><strong>Rabeya Islam Rima:</strong> Backend development, database integration.</li>
<li><strong>Sunehra Tabassum:</strong> Frontend development, UI/UX design.</li>
<li><strong>MST. Labonno Rahman Oishy:</strong> Testing, quality assurance, documentation.</li>
<li><strong>Nasrat Jahan:</strong> Full-stack support, admin panel, content management.</li>
</ol>