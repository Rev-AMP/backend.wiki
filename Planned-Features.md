Strike off the features (~~like this~~) as they are implemented!

## For Students

### User Info

- View/change email.

- Reset password.

- View name, roll no., address, phone no.

  - Can submit a change for review, needs to be accepted by management.

### Timetable

### Attendance

- Ability to set goals and seeing how many more classes they need to attend to achieve that goal.

### CBCS

### Extras

#### Lectures

- Attendance tracked from lecture directly - Teams keeps a track of each leave/join action

#### Timetable

- Clicking on a certain period in the timetable will take you to the (MS Teams) team, where you can directly join the lecture.

#### Attendance

- Automatically updated via MS Teams API, no need for professor to do anything.

#### Assignments

- Can view the template for the write-up.

- Can view exactly what all files need to be uploaded.

- Can view the submission dates.

## For Professors

### User Info

- View/change email.

- Reset password.

- View name, ID, address, phone no.

  - Can submit a change for review, needs to be accepted by management.

### Lectures

- Cancel lectures.

- Add, update and remove extra lectures.

    - Check will be made to see if timetable clear for all students in that panel, any conflicts will be reported so the professors can sort it out within themselves.

### Attendance

- View and edit attendance per lecture.

- View, accept or reject student issues for attendance in certain lectures.

- Monitor the overall attendance of their students in all their allotted classes.

### Extra

#### Attendance

- Attendance of professor tracked via MS Teams API.

  - If the professor isn't in the lecture room for more than 40(?)% of the time, the lecture is considered null and void.

#### Assignments

- Create, update and delete assignments in their allotted classes.

- View and grade all submissions for their assignments.

#### Timetable

- Clicking on a certain period in the timetable will take you to the (MS Teams) team, where you can directly join the lecture.

## For Management

The permission for each module is separate, and a management account can have any combination of permissions. The permissions are set while making the management account, and can be edited by a management account with the permission to edit others' permissions.

### Users

- Create, update, view and delete Student and Professor accounts.

- View, accept or reject changes submitted by users to certain user info.

### CBCS

- Create subjects and/or panels for each trimester.

  - Can set a one-panel selection (where one panel is selected for all subjects) or multi-panel selection (where separate panels are selected for separate subjects)

- Set start and end times for CBCS process.

### Timetable

- Make and Update Timetable for all trimesters or panels.

  - Students' and Professors' Timetables auto-generated from this, by fetching when their selected/allotted subject panels have a lecture.

### Attendance

- Track attendance of users (both students and professors).

  - per user.

  - per course (1 course = 1 panel of 1 subject in 1 trimester).

  - per lecture.