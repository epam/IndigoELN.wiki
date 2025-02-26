# Test Cases

| #  | Summary | Steps| Expected Result | Actual Results |
| ------------- | ------------- |------------- |------------- |------------- |
| 1 | Create New User |1. Login into application as default admin user.
2. Open Administration section and observe subsections.
3. Select “Users” subsection. Press “Create New User” button
4. Type “user1” in Login control, Type “User1” in First name and Last name  controls
5. Provide any email test@test and password. 
6. Choose TestRole from drop-down System Roles list.
7. Press “Save” button |1. Application opens. Left Tree contains following sections:
- My Bookmarks
- All Projects
- Administration
2. There are four available subsections in Administration section:
- Users
- Roles
- Templates
- Dictionaries
3. Empty “Create/Edit user” form is displayed. “Activated” checkbox is selected by default
4. Controls are populated
5. Controls are populated
6. Role is selected
7.  - New user is created and displayed in the table.
     - Green Info message: “The User "user1" is created”
     - Sorting is by Username in the alphabetical order by default |Pass |
| ------------- | ------------- |------------- |------------- |------------- |