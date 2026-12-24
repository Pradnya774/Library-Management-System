# Library-Management-System

## 1. project overview
The library management system is a software application use to manage library activities such as book management, user registration, book searching, issuing and returning book

## 2. Stakeholders|

|Sr. No. | Stakeholder | Responsibility |
|---|---|---|
| 1 | Admin | Manage users and system settings. |
| 2 | Librarian | Adds, Updates, issues and returns book. |
| 3 | Student | searches borrows and return books. |
| 4 | Faculty | searches and borrows books. |
| 5 | Library | Monitors library activities and report. |
| 6 | System | Calculates fines and manage notifications. |


## 3. User stories and Acceptance Criteria

### 3. US01 - User Registration

**As a ** Student,
** I Want** to register in the library system,
** So that** I can access library services.

**Acceptance Criteria:**
Users can enter name, email, phone number and student ID.
All mandetary fields must be complted. 
Duplicates email address should not be accepted.
A success message should appear after registration.

### US02 - User Login

**As a** Register User,
**I Want** to log in using my email and password,
**So that** I can my library account.

**Acceptance Criteria:**
Given the user has a registered account
when the user enters valid email and password
and click the login button
then the system should open the user dashboard

### US03 -Add and manage books
**As a** Librarian,
**I Want** to add, updates and delete book details,
**So that** I can maintain accurate library records.

**Acceptance Criteria:**
Given the librarian is logged into the system
when the librarian enters valid book details
and clicks add book
 and display a success message

### US04 - Search Books

**As a ** Student,
**I Want** to search books by title author or category,
**So that** I can easily find required books.

**Acceptance Criteria:**

Given the student is on the book search page 
when the student enters a valid book title
then the system should display matching books
and show their availability status

Scenario: search unavailable book

Given a book is not available in the library
when the student searches for that book
then the system should display its unavailable status


Scenario: book is not found

Given the entered keyword does not match any book
when the student performs a serach
then the system should display no books found

## Definition of Ready (DOR)

1. User story is clearly denfined.
2. Acceptance criteria are prepared.
3. Requirements are understod.
4. Priority is assigned.
5. Dependencies are identified.

## Definition of Done (DOR)

1. All acceptance criteria are satisfied.
2. Functionality is implement.
3. Testing is complated.
4. Code is merged into the main branch.











 

 





