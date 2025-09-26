# **Soul of Bangladesh** - Software Requirement Specification (v1.0)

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

**Date:** 16 September 2025

---

## **Revision History**
| Version | Date       | Description of Change                | Author |
|---------|------------|------------------------------------|--------|
| 1.0     | Sept 2025  | Initial Draft                       | Ameer, Labo |
| 1.1     | Sept 2025  | Added Chapter 2 content             | Sunehra Tabas |
| 1.2     | Sept 2025  | Updated Chapter 3 functional requirements | Rabeya Islam R |
| 1.3     | Sept 2025  | Final review                        | Nasrat, Aurnab, Rima, Sun |

---

## **1. Introduction**

### **1.1 Purpose**
The purpose of the **Soul of Bangladesh** project is to provide a dynamic digital platform that showcases and preserves the rich cultural heritage, traditions, and identity of Bangladesh...

### **1.2 Intended Audience**
- **System Administrators:** Manage content, accessibility, and security.  
- **Developers:** Implement features and maintain smooth user experience.  
- **Project Managers:** Monitor progress and ensure cultural accuracy.  
- **Testers/QA Team:** Verify usability and content accuracy.  
- **General Users / Visitors:** Explore culture interactively.  
- **Researchers/Educators:** Use platform for study and research.  
- **Documentation Writers/Trainers:** Create guides and tutorials.

### **1.3 Intended Use**
- **System Administrators:** Manage content, security, and accessibility.  
- **Developers:** Build interactive, multilingual, mobile-friendly features.  
- **Project Managers:** Allocate resources, oversee validation.  
- **General Users / Visitors:** Explore cultural content.  
- **Testers/QA Team:** Verify multimedia and navigation.  
- **Researchers/Educators:** Use platform for academic purposes.  
- **Documentation Writers/Trainers:** Prepare management guides.

### **1.4 Product Scope**
- **Purpose:** Digitally preserve and promote Bangladesh’s culture.  
- **Benefits & Objectives:** Cultural preservation, global promotion, educational resource, tourism support, interactive engagement.  
- **Alignment with National & Global Goals:** Supports SDG 4, SDG 8, SDG 11.  
- **Relation to National Strategies:** Digital heritage preservation, education, research, tourism support.

### **1.5 Risk Definitions**
- **Data Security Risk:** Unauthorized access or misuse of multimedia resources.  
- **System Downtime:** Server failures disrupting access.  
- **User Adoption Risk:** Platform not engaging enough.  
- **Data Accuracy Risk:** Incorrect cultural information.  
- **Regulatory Compliance Risk:** Copyright/data-sharing issues.

---

## **2. Overall Description**

### **2.1 User Classes and Characteristics**
- **Administrators:** Full system control, medium-high proficiency.  
- **Content Contributors / Cultural Experts:** Limited access to sections, basic-medium proficiency.  
- **General Users / Visitors:** Read-only with limited interaction, basic proficiency.  
- **Researchers / Educators:** Read-only, medium proficiency.  
- **Voting Panel Participants:** Voting only, basic proficiency.

### **2.2 User Needs**
- **Administrators:** Manage all content, monitor voting, track analytics.  
- **Content Contributors:** Create/verify content, moderate user feedback.  
- **General Users:** Browse content, vote, submit feedback.  
- **Researchers:** Access historical data, generate reports.  
- **Voting Participants:** Vote securely, track outcomes.

### **2.3 Operating Environment**
- **Hardware:** Desktop (i5/8GB), Laptop (i3/4GB), Mobile devices.  
- **OS:** Windows 10/11, macOS 10.15+, Linux Ubuntu 20.04+, Android/iOS.  
- **Software Components:** XAMPP, modern browsers, IDEs (VS Code, PHPStorm).  
- **Database Compatibility:** MySQL 8.0.  
- **Mobile Access:** Requires live deployment for full access.  
- **Interoperability:** Accessible via modern web browsers.

### **2.4 Constraints**
- Content accuracy, voting integrity, resource limits, connectivity, scalability, technology stack.

### **2.5 Assumptions & Dependencies**
- Users have access to devices, basic digital literacy.  
- Timely content updates by contributors.  
- Stable regulatory policies and infrastructure.

---

# Chapter 3: Requirements

## 3.1 Functional Requirements

### 3.1.1 User Access and Authentication
- **User Story 1:** As a new user, I want to register using my email and name, so that I can securely access the system.  
  - **Success:**
    - System validates email format and ensures name is not empty.
    - Account successfully created in the database.
    - Verification email is sent with a secure activation link.
    - User receives confirmation of successful registration.
  - **Failure:**
    - Registration blocked if email or name is missing.
    - Duplicate email detection prevents account creation.
    - Expired or malformed verification links trigger error notifications.
- **User Story 2:** As a new user, I want to register using social login, so that I can access the system quickly without manual account creation.  
  - **Success:**
    - Social login credentials verified with the provider.
    - Account automatically linked to the social media ID.
    - User redirected to dashboard immediately after login.
  - **Failure:**
    - Invalid or revoked social credentials are rejected.
    - Duplicate accounts prevented if email already exists.
- **User Story 3:** As a new user, I want to receive a verification email, so that my account is secured and activated properly.  
  - **Success:**
    - Verification email sent successfully.
    - Clicking the verification link confirms account activation.
    - System notifies user of successful verification.
  - **Failure:**
    - Expired or invalid links block account activation.
    - System prompts user to request a new verification email.

### 3.1.2 User Login
- **User Story 1:** As a registered user, I want to log in with my email and password, so that I can securely access my dashboard.  
  - **Success:**
    - Credentials are verified against the database.
    - User redirected to personalized dashboard.
    - Session token created for secure access.
  - **Failure:**
    - Invalid email or password rejected.
    - Account temporarily locked after multiple failed attempts.
- **User Story 2:** As a registered user, I want to stay logged in, so that I don’t have to enter credentials every time I access the system.  
  - **Success:**
    - Persistent session established with secure cookies.
    - Auto-login available on subsequent visits.
  - **Failure:**
    - Expired or invalid session forces re-login.
    - Multiple devices triggering conflicts logged and alerted.
- **User Story 3:** As a registered user, I want alerts after multiple failed login attempts, so that I can detect potential unauthorized access.  
  - **Success:**
    - System detects repeated failed attempts and notifies user via email/app.
    - Optional CAPTCHA or temporary lockout applied to protect account.
  - **Failure:**
    - System fails to log repeated failed attempts → no alert sent.
    - User remains unaware of potential attacks.

### 3.1.3 Password Reset
- **User Story 1:** Reset via email.  
  - **Success:**
    - System validates registered email and sends reset link.
    - Password updated securely after user follows the link.
    - Confirmation notification sent post-reset.
  - **Failure:**
    - Unregistered emails are rejected.
    - Expired or tampered links blocked.
    - System prompts user to retry reset if errors occur.
- **User Story 2:** Reset via security questions.  
  - **Success:**
    - Security questions verified successfully.
    - User allowed to set new password.
    - Confirmation displayed and sent via email/app.
  - **Failure:**
    - Incorrect answers blocked.
    - System prompts user to try alternative recovery method.
- **User Story 3:** Confirmation after password change.  
  - **Success:**
    - Confirmation email or in-app notification delivered.
    - User advised to log in with the new password.
  - **Failure:**
    - Failure to send confirmation triggers error alert.
    - System logs issue for admin review.

### 3.1.4 History Management
- **User Story 1:** Users can view historical events chronologically.  
- **User Story 2:** Admin can add/edit historical events with descriptions and images.  
- **User Story 3:** Users can search and filter events by year or category.  

### 3.1.5 Wars and Conflicts
- **User Story 1:** Users can explore war timelines and key events.  
- **User Story 2:** Admin can manage wars, battles, and related media.  
- **User Story 3:** Users can filter wars by year or region.

### 3.1.6 Prime Ministers Management
- **User Story 1:** Users can view PM profiles, achievements, and failures.  
- **User Story 2:** Admin can add/edit PM profiles and achievements.  
- **User Story 3:** Users can vote or share opinions on PMs.

### 3.1.7 Heritage and Natural Geography
- **User Story 1:** Explore heritage sites with images and info.  
- **User Story 2:** Admin can manage rivers, hills, and Sundarbans info.  
- **User Story 3:** Users can view seasonal events and festivals.

### 3.1.8 Food, Festivals, Journal/Magazine
- **User Story 1:** Explore traditional foods with recipes.  
- **User Story 2:** Explore festivals with dates and multimedia content.  
- **User Story 3:** Read daily journal/magazine content.

### 3.1.9 Sports and Transport
- **User Story 1:** View traditional and modern sports.  
- **User Story 2:** Admin manages transport infrastructure info.  
- **User Story 3:** Users filter transport info by type.

### 3.1.10 Education, Marketplace, Sponsorship
- **User Story 1:** Explore schools, colleges, universities.  
- **User Story 2:** Admin showcases sponsored products.  
- **User Story 3:** Users see sponsored content alongside articles.

---
### **3.2 Non-Functional Requirements (NFRs)**
- **Performance:** Pages load <3s, voting <2s.  
- **Scalability:** Support 10k concurrent users.  
- **Security:** Password hashing, HTTPS, role-based access.  
- **Usability:** Intuitive, responsive interface.  
- **Maintainability:** Modular, documented code.  
- **Availability/Reliability:** 99% uptime.  
- **Extensibility:** Easily add new modules and media types.

---

## **Appendix A: Glossary**
- **Soul of Bangladesh:** Digital cultural platform.  
- **Admin:** Full system access user.  
- **General User:** Visitor or registered user.  
- **Historical Events:** Chronological events with media.  
- **Wars & Conflicts:** Timelines with filters and media.  
- **Prime Ministers:** Profiles, achievements, failures, voting.  
- **Heritage Sites:** Cultural landmarks with interactive maps.  
- **Seasons & Festivals:** Seasonal events and notifications.  
- **Food Recipes:** Traditional dishes with instructions and media.  
- **Journal/Magazine:** Articles with interactive features.  
- **Sports & Transport:** Info on sports, infrastructure.  
- **Education:** Schools, colleges, universities info.  
- **Marketplace / Sponsored Products:** RootBD campaigns.  
- **Voting System:** PM polls and analytics.  
- **Media Content:** Images, videos, interactive maps.  
- **RBAC:** Role-based access control.  
- **Responsive Interface:** Device-adaptive layout.  
- **HTTPS:** Secure client-server communication.  
- **Audit Log:** Track all admin/user actions.  
- **Backup & Restore:** System data recovery.  
- **Sensitive Data:** Confidential info (votes, profiles, comments).

