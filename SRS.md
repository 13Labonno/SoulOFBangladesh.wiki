# **Software Requirement Specification (SRS)**
## **Soul Of Bangladesh (v1.0)**

**Course Code:** ICE-4102  
**Course Title:** Software Testing and Maintenance Lab  

**Submitted by:**  
- Ameer Sohail Aurnab (2254901011)  
- Sunehra Tabassum (2254901047)  
- Rabeya Islam Rima (2254901055)  
- Nasrat Jahan (2254901061)  
- Mst. Labonno Rahman Oishy (2254901107)  

**Submitted to:**  
- Dr. Md. Musfique Anwar, Professor, CSE, JU  
- Md. Sazzadul Islam Prottasha, Lecturer, ICT, BUP  

**Department:** Information and Communication Engineering  
**University:** Bangladesh University of Professionals, Dhaka, Bangladesh  

**Date:** 16 September 2025  

---

## **Contents**
1. [Revision History](#revision-history)  
2. [Introduction](#introduction)  
    - Purpose  
    - Intended Audience  
    - Intended Use  
    - Product Scope  
    - Risk Definitions  
3. [Overall Description](#overall-description)  
    - User Classes and Characteristics  
    - User Needs  
    - Operating Environment  
    - Constraints  
    - Assumptions and Dependencies  
4. [Requirements](#requirements)  
    - Functional Requirements  
    - Non-Functional Requirements  
5. [Appendix A: Glossary](#appendix-a-glossary)  

---

## **Revision History**
| Revision | Date | Description | Author |
|----------|------|-------------|--------|
| 1.0 | 10 Sept 2025 | Initial Draft | Ameer, Labonno |
| 1.1 | 12 Sept 2025 | Added Chapter 2 content | Sunehra Tabassum |
| 1.2 | 14 Sept 2025 | Updated Chapter 3 functional requirements | Rabeya Islam Rima |
| 1.3 | 16 Sept 2025 | Final review | Nasrat, Aurnab, Rima, Sunehra, Labonno |

---

## **Introduction**

### **1.1 Purpose**
The **Soul of Bangladesh** project provides a dynamic digital platform showcasing the rich cultural heritage, traditions, and identity of Bangladesh. It serves as a knowledge hub where users can explore **history, education, heritage sites, food, rivers, bridges, sports, seasons, and festivals**. The system encourages **cultural pride** and ensures global audiences understand Bangladesh's roots.

### **1.2 Intended Audience**
- **System Administrators:** Manage platform, content updates, and ensure accessibility.  
- **Developers:** Implement interactive features, responsive design, and smooth UX.  
- **Project Managers:** Monitor progress, allocate resources, and ensure project goals.  
- **Testers/QA Team:** Verify usability and validate content accuracy.  
- **General Users / Visitors:** Explore Bangladesh’s culture, history, and traditions.  
- **Researchers / Educators:** Use platform as academic or cultural resource.  
- **Documentation Writers / Trainers:** Prepare guides and tutorials for platform management.  

### **1.3 Intended Use**
- **System Administrators:** Manage content, security, and performance.  
- **Developers:** Build interactive, multilingual, mobile-friendly features.  
- **Project Managers:** Plan development stages and collaborate with experts.  
- **General Users / Visitors:** Explore and interact with cultural content.  
- **QA Team:** Test usability and content accuracy.  
- **Researchers / Educators:** Use platform for research and education.  
- **Documentation Writers / Trainers:** Create manuals and tutorials.  

### **1.4 Product Scope**
- **Purpose:** Digitally preserve and promote Bangladesh’s culture.  
- **Benefits and Objectives:**  
  - Cultural Preservation  
  - Global Promotion  
  - Educational Resource  
  - Tourism Support  
  - Interactive Engagement  
- **Alignment with National & Global Goals:** Supports SDG4 (Quality Education), SDG8 (Sustainable Tourism), and SDG11 (Cultural Preservation).  
- **Relation to National Strategies:** Supports digital heritage preservation, global awareness, educational resources, and tourism promotion.  

### **1.5 Risk Definitions**
- **Data Security Risk:** Unauthorized access could harm credibility. Mitigated by access control and secure hosting.  
- **System Downtime:** Crashes disrupt access. Mitigated by backups and monitoring.  
- **User Adoption Risk:** Non-engaging platform may lose audience. Mitigated by interactive UI and updates.  
- **Data Accuracy Risk:** Incorrect info harms authenticity. Mitigated by expert validation.  
- **Regulatory Compliance Risk:** Must follow copyright and cultural ethics policies.  

---

## **Overall Description**

### **2.1 User Classes and Characteristics**
- **Administrators:** Full system control, monitor content, engagement metrics.  
- **Content Contributors / Experts:** Add/update cultural, historical, political content.  
- **General Users / Visitors:** Read-only with limited interactions (voting).  
- **Researchers / Educators:** Read-only access for academic research.  
- **Voting Panel Participants:** Can vote securely, limited to voting functionality.  

### **2.2 User Needs**
- **Administrators:** Manage content, monitor voting, track analytics.  
- **Content Contributors / Experts:** Maintain accurate content, moderate contributions.  
- **General Users / Visitors:** Browse content, participate in voting, submit feedback.  
- **Researchers / Educators:** Generate reports, summarize historical/political data.  
- **Voting Panel Participants:** Securely cast votes, receive notifications.  

### **2.3 Operating Environment**
- **Hardware:** PCs, laptops, smartphones/tablets.  
- **OS:** Windows 10/11, macOS Catalina+, Ubuntu 20.04+, Android/iOS.  
- **Software:** XAMPP, modern browsers, VS Code/PHPStorm.  
- **Database:** MySQL 8.0  
- **Mobile Access:** Full access via live server; testing via local IP possible.  
- **Interoperability:** Accessible via modern browsers across devices.  

### **2.4 Constraints**
- Content must be verified by experts.  
- Voting integrity ensured (one vote per user).  
- Multimedia optimized for performance.  
- Stable internet required for interactive sections.  
- Scalable to include new categories and content.  
- Technology stack: PHP, HTML, CSS, JS, MySQL.  

### **2.5 Assumptions and Dependencies**
- Users have access to devices and basic digital literacy.  
- External data sources may be integrated.  
- Regulatory policies assumed stable.  
- Timely content updates expected.  
- Infrastructure available for synchronization and notifications.  

---

## **Requirements**

### **3.1 Functional Requirements**

#### **3.1.1 User Access and System Management**

**User Authentication:**  

- **User Story 1:** As a new user, I want to register with my email and name so that I can securely access the system.  
  **Success:**  
  - Valid email format and non-empty name are checked.  
  - Account created in database.  
  - Verification email with secure link sent and confirmation message shown.  
  **Failure:**  
  - Empty email or name blocks registration.  
  - Duplicate email rejected.  
  - Expired or malformed verification link shows error message.  

- **User Story 2:** As a user, I want to log in with my email and password so that I can access my dashboard securely.  
  **Success:**  
  - Credentials validated with database.  
  - User redirected to dashboard.  
  - Session token created for secure session.  
  **Failure:**  
  - Wrong credentials rejected.  
  - Multiple failed attempts trigger temporary lockout.  

- **User Story 3:** As a user, I want to stay logged in so that I don’t need to re-enter credentials each time.  
  **Success:**  
  - Persistent session established with cookies.  
  - Auto-login on future visits enabled.  
  **Failure:**  
  - Expired session requires re-login.  
  - Conflicting devices trigger login alert.  

**Password Reset:**  

- **User Story 4:** As a user, I want to reset my password via email so that I can regain access.  
  **Success:**  
  - System validates email.  
  - Reset link sent.  
  - Password updated after link followed.  
  **Failure:**  
  - Unregistered email rejected.  
  - Expired link blocked.  

- **User Story 5:** As a user, I want to reset my password with security questions so that I can recover my account without email.  
  **Success:**  
  - Security questions verified correctly.  
  - New password set.  
  - Confirmation sent.  
  **Failure:**  
  - Wrong answers rejected.  
  - Alternative recovery suggested.  

**Magazine Publication:**  

- **User Story 6:** As a user, I want to read daily magazine/journal content so that I can stay informed.  
  **Success:**  
  - Articles displayed with media.  
  - Comments and feedback enabled.  
  - Notifications for new publications.  
  **Failure:**  
  - Missing content shows error.  
  - Broken media replaced with placeholders.  

- **User Story 7:** As an admin, I want to publish/edit/delete journal articles so that users always see updated content.  
  **Success:**  
  - Articles created or edited with validation.  
  - Changes updated for all users.  
  **Failure:**  
  - Unauthorized edits blocked.  
  - Invalid input rejected.  

**Sponsorship Management:**  

- **User Story 8:** As a user, I want to see sponsored content beside articles so that I know about campaigns.  
  **Success:**  
  - Sponsored info displayed clearly.  
  - Campaign links functional.  
  **Failure:**  
  - Missing sponsorship hidden.  
  - Broken links show fallback message.  

- **User Story 9:** As an admin, I want to manage sponsored products so that campaigns are promoted effectively.  
  **Success:**  
  - Sponsored products displayed with media.  
  - Linked to related articles.  
  **Failure:**  
  - Invalid or missing data rejected.  

#### **3.1.2 History, Politics, Seasons, Sundarbans**

**History:**  

- **User Story 1:** As a user, I want to view historical events chronologically so that I can understand timelines.  
  **Success:** Events shown with titles, dates, and descriptions.  
  **Failure:** Missing data shows error.  

- **User Story 2:** As an admin, I want to add/edit/delete history so that content is accurate.  
  **Success:** Changes updated for all users.  
  **Failure:** Unauthorized edits blocked.  

**Politics (Prime Ministers):**  

- **User Story 3:** As a user, I want to view Prime Ministers’ profiles so that I can learn their achievements and failures.  
  **Success:** Detailed profiles displayed with policies and media.  
  **Failure:** Missing data results in incomplete profile.  

- **User Story 4:** As a user, I want to vote for PMs so that I can share opinions.  
  **Success:** Vote submitted successfully; confirmation displayed.  
  **Failure:** Duplicate vote blocked.  

**Seasons & Sundarbans:**  

- **User Story 5:** As a user, I want to explore seasonal events and festivals so that I can plan visits.  
  **Success:** Events shown with dates; filters available.  
  **Failure:** Invalid filter shows empty results.  

- **User Story 6:** As an admin, I want to manage Sundarbans info so that users see correct environmental data.  
  **Success:** Admin edits reflected with maps and media.  
  **Failure:** Unauthorized edits blocked; invalid input rejected.  

#### **3.1.3 Education**

- **User Story 1:** As a user, I want to explore schools, colleges, and universities so that I can find institutions easily.  
  **Success:**  
  - Institutions displayed with names, stats, programs offered, and images.  
  - Search and filter options work (by location, type, ranking).  
  - Links to institution websites available.  
  **Failure:**  
  - Missing fields prevent display.  
  - Broken images replaced with placeholders.  
  - Invalid filters return empty results.  

- **User Story 2:** As an admin, I want to update education info so that content remains current and accurate.  
  **Success:**  
  - Admin can add, edit, or delete institution details.  
  - Changes reflected immediately to all users.  
  - Validation ensures complete entries (name, location, programs).  
  **Failure:**  
  - Unauthorized edits blocked.  
  - Invalid or incomplete inputs rejected.  

#### **3.1.4 Culture**

- **User Story 1:** As a user, I want to explore cultural programs (e.g., Putul Nach, Rabindro Joyonti, Pohela Boishakh) so that I can learn about and participate in them.  
  **Success:**  
  - List of programs displayed with dates and times.  
  - Photos, videos, and media attached for each program.  
  - Notifications or reminders available for upcoming programs.  
  - Filter by region, type, or popularity.  
  **Failure:**  
  - Missing program data blocks display.  
  - Broken media replaced with placeholders.  
  - Invalid filters return empty results.  

- **User Story 2:** As a user, I want to explore cultural festivals so that I can understand traditions.  
  **Success:**  
  - Festivals displayed with dates, location, description, and media.  
  - Option to bookmark or share festivals.  
  - Notifications available for upcoming events.  
  **Failure:**  
  - Missing festival data shows error.  
  - Broken media replaced with placeholders.  
  - Invalid filter returns empty results.  

#### **3.1.5 Rivers**

- **User Story 1:** As a user, I want to explore river info so that I can understand their importance in Bangladesh.  
  **Success:**  
  - Rivers displayed with names, maps, length, tributaries, and media.  
  - Info about historical, environmental, and economic significance included.  
  - Option to filter rivers by region or type.  
  **Failure:**  
  - Missing river info blocks display.  
  - Broken maps or images replaced with placeholders.  
  - Invalid filters return empty results.  

- **User Story 2:** As an admin, I want to manage river info so that users see correct and updated data.  
  **Success:**  
  - Admin can add, edit, or delete river info.  
  - Changes updated instantly for all users.  
  - Validation ensures all required fields are filled.  
  **Failure:**  
  - Unauthorized edits blocked.  
  - Invalid or incomplete inputs rejected.  

#### **3.1.6 Festivals**

- **User Story 1:** As a user, I want to view upcoming festivals so that I can participate and celebrate.  
  **Success:**  
  - Festival names, dates, locations, and descriptions displayed.  
  - Media (photos, videos) attached.  
  - Notifications or reminders available.  
  - Option to bookmark, share, or add to personal calendar.  
  **Failure:**  
  - Missing dates, locations, or descriptions prevent display.  
  - Broken media replaced with placeholders.  
  - Invalid filter inputs return empty results.  

- **User Story 2:** As an admin, I want to manage festival content so that users always have updated info.  
  **Success:**  
  - Admin can add, edit, or delete festival entries.  
  - Validation ensures complete data.  
  - Changes reflected immediately for all users.  
  **Failure:**  
  - Unauthorized edits blocked.  
  - Invalid or incomplete inputs rejected.  

- **User Story 3:** As a user, I want to filter festivals by type (religious, national, cultural) so that I can find relevant events.  
  **Success:**  
  - Filters return accurate results.  
  - Multiple filters can be combined.  
  - Search results updated dynamically.  
  **Failure:**  
  - Invalid filter inputs return empty results.  
  - System ignores unsupported filter combinations.  


#### **3.1.7 Heritage and Tourist Spots**

- **User Story 1:** As a user, I want to explore heritage sites so that I can learn about cultural landmarks interactively.  
  **Success:**  
  - Sites displayed with history, cultural background, and significance.  
  - Media (images, videos, 3D tours) linked.  
  - Interactive map shows locations.  
  **Failure:**  
  - Missing historical details show error message.  
  - Broken links trigger fallback content.  

- **User Story 2:** As a tourist, I want to explore tourist spots connected with heritage sites so that I can plan visits.  
  **Success:**  
  - Tourist info displayed (entry fees, hours, nearby hotels).  
  - History background shown.  
  - Option to bookmark and plan itineraries.  
  **Failure:**  
  - Missing tourist info shows incomplete display.  
  - Invalid input prompts alternative suggestions.  

- **User Story 3:** As an admin, I want to add, edit, or delete heritage and tourist spot details so that information stays correct.  
  **Success:**  
  - Admin updates reflected instantly.  
  - Validation ensures complete entries.  
  **Failure:**  
  - Unauthorized edits blocked.  
  - Invalid input rejected.  

#### **3.1.8 Sports**

- **User Story 1:** As a user, I want to view traditional and modern sports so that I can learn rules and history.  
  **Success:**  
  - Sports info displayed with history, rules, and media.  
  - Searchable by type, popularity, or region.  
  **Failure:**  
  - Missing sports info blocks display.  

- **User Story 2:** As a user, I want to learn about notable players so that I can understand their achievements.  
  **Success:**  
  - Player profile displayed with biography, achievements, and media.  
  **Failure:**  
  - Missing data shows partial profile.  

#### **3.1.9 Transport**

- **User Story 1:** As a user, I want to learn about transport systems so that I can plan travel.  
  **Success:**  
  - Transport info displayed with maps, routes, and media.  
  **Failure:**  
  - Missing route or schedule data shows error.  

#### **3.1.10 Hills**

- **User Story 1:** As a user, I want to explore hill areas so that I can plan trips.  
  **Success:**  
  - Hills displayed with maps.  
  - Tourism info available.  
  - Images and descriptions shown.  
  **Failure:**  
  - Missing data blocks display.  
  - Invalid media replaced with placeholders.  

### **3.2 Non-Functional Requirements**

- **Performance:** Pages load <3s; multimedia streams smoothly; voting/analytics update <2s.  
- **Scalability:** 10,000+ concurrent users; optimized queries; horizontal scaling.  
- **Security:** Passwords hashed; HTTPS; SQLi/XSS/CSRF protections.  
- **Usability:** Responsive, multilingual, accessible.  
- **Maintainability:** Modular code; documented; logs maintained; normalized DB.  
- **Availability/Reliability:** 99% uptime; redundant servers; offline caching.  
- **Extensibility:** APIs support new modules, third-party apps, future media formats.  

## **Appendix A: Glossary**
- **Soul of Bangladesh:** Platform showcasing Bangladesh’s cultural essence.  
- **Admin:** Full system access.  
- **General User:** Browse content, vote, interact with articles.  
- **Historical Events:** Chronological events with descriptions/media.  
- **Wars and Conflicts:** Wars/battles with timelines/media.  
- **Prime Ministers:** Profiles, achievements, failures, voting functionality.  
- **Heritage Sites:** Cultural landmarks with images/maps.  
- **Natural Geography:** Rivers, hills, Sundarbans.  
- **Seasons & Festivals:** Events with dates, locations, notifications.  
- **Food Recipes:** Traditional dishes with preparation steps and media.  
- **Journal/Magazine:** Articles with interactive features.  
- **Sports:** Rules, history, notable players.  
- **Transport Infrastructure:** Roads, rail, waterways info.  
- **Education:** Schools/colleges/universities info.  
- **Marketplace / Sponsored Products:** Products linked to campaigns.  
- **Voting System:** Vote for PMs or polls securely.  
- **Filter & Search:** Filter content by year, region, type.  
- **Media Content:** Images, videos, interactive maps.  
- **RBAC:** Role-based access control.  
- **Responsive Web Interface:** Adapts to device screen size.  
- **HTTPS:** Secure client-server communication.  
- **Audit Log:** Records admin/user actions.  
- **Backup & Restore:** Saves and restores system data.  
- **Sensitive Data:** Confidential info like votes and personal profiles.  


