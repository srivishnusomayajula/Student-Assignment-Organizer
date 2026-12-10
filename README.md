# Student Assignment Organizer

## COM 437 – Android Development
### Module 8 – Android App Final Submission

**Student:** Srivishnu Somayajula  
**University:** Saint Leo University  
**Professor:** Okey Igbonagwam  
**Current Version:** 2.0  
**Date:** December 9, 2026

---

## Previous Module Submission

The original Module 5 progress report and application source have been preserved for grading and documentation purposes.

[View Original Module 5 README](README_Module5.md)

[View Module 5 Application Source](StudentAssignmentOrganizer_DateFixed.aia)

---

## Download the Application

[Download Android APK](https://raw.githubusercontent.com/srivishnusomayajula/Student-Assignment-Organizer/main/StudentAssignmentOrganizer_Module8_Updated.apk)

[Download Application Source Code (.aia)](https://raw.githubusercontent.com/srivishnusomayajula/Student-Assignment-Organizer/main/StudentAssignmentOrganizer_Module8_Updated.aia)

[Download Complete Project ZIP](https://raw.githubusercontent.com/srivishnusomayajula/Student-Assignment-Organizer/main/Srivishnu_Module8_Project.zip)

### Scan to Download the Android Application

<img src="Srivishnu_Module8_APK_QR.png" alt="Student Assignment Organizer APK Download QR Code" width="250">

The QR code was tested using a mobile phone and successfully opened the Android APK download prompt.

The application is designed for Android devices.

---

## 1. Project Description

The Student Assignment Organizer is an Android application designed to help college students manage assignments, quizzes, projects, and academic deadlines in one convenient location.

As a Computer Information Systems student, I understand the challenges of managing assignments from multiple courses. My goal was to develop a simple application that helps students organize academic responsibilities and monitor their progress.

Planning and monitoring progress are important aspects of self-regulated learning (Zimmerman, 2002). This application supports these practices through centralized assignment organization and progress tracking.

## 2. Problem Addressed

College students frequently manage academic responsibilities across multiple courses and learning platforms. Remembering deadlines and keeping track of completed assignments can become challenging.

The Student Assignment Organizer addresses these challenges by providing:

- Centralized assignment management.
- Course-based organization.
- Automatic deadline reminders while the application is open.
- Upcoming assignment tracking.
- Completed assignment tracking.
- A simple and readable user interface.

The application helps students maintain an organized record of their academic responsibilities without relying entirely on memory.

## 3. Project Objectives

- Develop a functional Android application.
- Provide a simple assignment management system.
- Allow students to select courses and deadlines.
- Store assignment information locally.
- Provide automatic deadline reminders.
- Track completed and upcoming assignments.
- Provide visual and audio feedback.
- Document the development process using GitHub.

## 4. Application Platform

The application was developed for the Android platform using MIT App Inventor.

### Development Tools

- MIT App Inventor Designer
- MIT App Inventor Blocks Editor
- TinyDB
- Clock
- Notifier
- Sound
- Canvas
- GitHub
- GitHub Wiki

The application uses event-driven visual programming and is available as an editable AIA project and an installable Android APK.

## 5. Front-End and Back-End Support

### Front-End Design

The application interface includes:

- Student Assignment Organizer logo
- Welcome label
- Assignment title input
- Course selection spinner
- Due-date picker
- Reminder checkbox
- Save Assignment button
- Upcoming Assignments list
- Mark as Completed button
- Progress tracking canvas

The interface uses blue, purple, green, and white colors to distinguish important actions and improve readability.

### Back-End Design

The application uses TinyDB for persistent local data storage.

Assignment information and completed assignment counts are stored locally. Global variables manage the assignment list, completion count, and reminder date.

TinyDB provides persistent local storage for MIT App Inventor applications (MIT App Inventor, n.d.).

The current application does not require an external server, cloud database, or SQLite database.

## 6. Required UI Components

| Component | Application Implementation |
|---|---|
| Button | Save Assignment and Mark as Completed |
| Image | Student Assignment Organizer logo |
| Canvas | Completed and upcoming assignment counters |
| Sound | Assignment completion audio feedback |
| Arrangement | Organization of the user interface |
| Sensor | Clock-based deadline checking |

All six required component categories are included in the application.

## 7. Block Editor Content

### Component Behaviors

The application contains programming logic for:

- Input validation
- Assignment saving
- Course selection
- Due-date selection
- Persistent data storage
- Assignment completion
- Progress tracking
- Automatic deadline reminders
- Audio feedback

### Event Handlers

- Screen1.Initialize
- SaveAssignmentButton.Click
- CompleteAssignmentButton.Click
- DueDatePicker.AfterDateSet
- CourseSpinner.AfterSelecting
- DeadlineClock.Timer

The course-selection event handler uses the selection argument to update the assignment title input hint according to the selected course.

### Global Variables

| Variable | Purpose |
|---|---|
| Assignments | Maintains assignment records |
| CompletedCount | Tracks completed assignments |
| LastReminderDate | Supports reminder processing |

These variables support assignment management, progress tracking, and notification logic.

## 8. Application Functionality

### Assignment Management

Students can enter an assignment title, select a course, choose a due date, and save the assignment.

### Course Organization

Assignments can be associated with individual courses to help students identify their academic responsibilities.

### Due-Date Selection

The DatePicker component allows students to select and display assignment deadlines.

### Automatic Deadline Reminders

The Clock component checks assignment deadlines while the application is open. The Notifier component displays reminder messages for eligible assignments.

Students can enable or disable reminders when saving assignments.

I observed the automatic deadline reminder notification working during testing.

### Persistent Data Storage

TinyDB retains assignment information and completed assignment counts.

### Assignment Completion

Students can select an upcoming assignment and mark it as completed. The application updates the upcoming assignment list and completed assignment count.

### Audio Feedback

The application plays a completion sound when an assignment is successfully marked as completed.

### Progress Tracking

The Canvas component displays completed and upcoming assignment counts, allowing students to monitor their academic progress.

### Input Validation

The application checks required information before saving an assignment. It also checks whether an assignment has been selected before completing it.

## 9. Application Design and Wireframe

The application uses a single-screen interface to provide convenient access to its main features.

### Interface Structure

    Student Assignment Organizer
                |
             App Logo
                |
         Welcome, Student!
                |
         Assignment Title
                |
          Select Course
                |
         Select Due Date
                |
         Reminder Checkbox
                |
         Save Assignment
                |
       Upcoming Assignments
                |
         Mark as Completed
                |
      Completed / Upcoming

The interface minimizes unnecessary navigation and supports a straightforward assignment management process.

Additional design documentation is available in the GitHub Wiki.

## 10. Application Testing Results

| Feature | Testing Result |
|---|---|
| Application interface | Passed |
| Assignment title entry | Passed |
| Course selection | Passed |
| Due-date selection | Passed |
| Assignment saving | Passed |
| Multiple assignment management | Passed |
| Persistent local storage | Passed |
| Assignment completion | Passed |
| Progress tracking | Passed |
| Completion sound | Passed |
| Course-selection event argument | Passed |
| Automatic deadline reminder | Passed in my observed test |
| APK compilation | Successful |
| APK download QR code | Download prompt verified |
| GitHub application publication | Completed |

Core application functionality was demonstrated during web-preview testing across the development milestones.

Earlier browser testing encountered freezing. Native Android runtime verification remains pending because the Android emulator did not launch successfully.

The Android APK was successfully compiled and published on GitHub. The QR code was also tested using a mobile phone and successfully opened the APK download prompt.

## 11. Version Changelog

| Version | Development Milestone |
|---|---|
| 1.0 | Initial application concept and project objectives |
| 1.1 | Application research and feature planning |
| 1.2 | User interface and wireframe design |
| 1.3 | Assignment management and TinyDB integration |
| 1.4 | Due-date correction and input validation |
| 1.5 | Module 5 development progress and testing |
| 2.0 | Module 8 functionality updates, APK compilation, QR code, and final portfolio publication |

These version numbers represent documented project development milestones.

### Previous Version – Module 5

The Module 5 version established the core application functionality, including assignment management, due-date selection, local storage, completion tracking, and audio feedback.

The original Module 5 README and source file remain available in this repository.

### Current Version – Module 8

The Module 8 version includes:

- Updated course-selection event handling.
- Course-specific assignment input hints.
- Revised automatic reminder logic.
- Successful Android APK compilation.
- Published application source code.
- Complete ZIP project package.
- APK download QR code.
- Final project documentation.
- Personal project reflection.
- Formal outline report.
- Investor-focused presentation.

### Future Versions

Future versions could include calendar integration, assignment editing, additional reminder options, cloud synchronization, accessibility improvements, and expanded Android device testing.

## 12. Final Application Portfolio

### Application Name

Student Assignment Organizer

### Portfolio Publication Status

| Portfolio Component | Status |
|---|---|
| Application name | Completed |
| Application source code | Published |
| Android APK | Published |
| ZIP project package | Published |
| APK download QR code | Published |
| QR code download prompt | Tested successfully |
| Personal reflection | Published in Wiki |
| Final project outline | Published in Wiki |
| Formal outline report | Prepared |
| Investor presentation | Prepared |
| Previous Module 5 documentation | Preserved |

### Application Files

- StudentAssignmentOrganizer_Module8_Updated.aia
- StudentAssignmentOrganizer_Module8_Updated.apk
- Srivishnu_Module8_Project.zip
- Srivishnu_Module8_APK_QR.png

### Academic Submission Files

- Srivishnu_Mod8_Final.docx
- Srivishnu_PPT_Module8.pptx
- README.md

### Previous Development Files

- README_Module5.md
- StudentAssignmentOrganizer_DateFixed.aia

The previous development files have been preserved to document the application's progress throughout the course.

## 13. Personal Project Reflection

Developing the Student Assignment Organizer was a valuable learning experience that helped me understand how mobile application design, programming logic, data storage, and user interaction work together.

One of the most important challenges I encountered involved the due-date selection feature. The application interface initially appeared correct, but the selected date was not being saved properly. Correcting this problem helped me understand the importance of event handlers and component properties.

Working with TinyDB and global variables improved my understanding of persistent data storage and application state management.

Implementing assignment completion and progress tracking demonstrated how user actions can update stored information and provide immediate visual and audio feedback.

The automatic reminder feature introduced me to time-based events and notification logic. Observing the reminder notification working helped me understand how the Clock and Notifier components interact.

The emulator difficulties also taught me that successful compilation and successful runtime testing are different stages of application development.

Using GitHub throughout the project helped me understand version control, project documentation, and the importance of preserving previous development milestones.

Creating the application APK, ZIP package, and download QR code introduced me to the process of preparing a mobile application for distribution.

As a Computer Information Systems student, this project allowed me to apply technical concepts to a practical problem that college students experience in their everyday academic lives.

Overall, this experience strengthened my understanding of Android development, debugging, application design, problem-solving, and professional software documentation.

## 14. Investor Opportunity

The Student Assignment Organizer addresses a practical academic organization problem experienced by college students.

### Target Audience

- College students
- University students
- Students managing multiple courses
- Students seeking a simple academic organization tool

### Application Value

The potential advantages of the application include:

- Simple and readable user interface.
- Centralized assignment management.
- Local data storage.
- Automatic deadline reminders.
- Academic progress tracking.
- Visual and audio feedback.
- Potential for future educational integrations.

Future investment could support additional usability testing, accessibility improvements, calendar integration, and expanded application functionality.

A proposed next step would be a small student pilot after native Android runtime validation.

## 15. Future Improvements

Future development priorities include:

- Complete native Android runtime testing.
- Expand reminder scheduling options.
- Add assignment editing functionality.
- Introduce assignment priority levels.
- Add calendar integration.
- Improve accessibility features.
- Explore cloud synchronization and backup.
- Conduct additional student usability testing.

These improvements could increase the application's usefulness and support potential adoption within educational environments.

## 16. GitHub Project Documentation

The GitHub Wiki contains seven pages documenting the application concept, research, design, development progress, testing, and final project reflection.

[View Complete Project Wiki](https://github.com/srivishnusomayajula/Student-Assignment-Organizer/wiki)

[View Final Module 8 Outline and Reflection](https://github.com/srivishnusomayajula/Student-Assignment-Organizer/wiki/Module-8---Final-Android-App-Submission-and-Project-Reflection)

[View Original Module 5 README](README_Module5.md)

[View GitHub Repository](https://github.com/srivishnusomayajula/Student-Assignment-Organizer)

## 17. Conclusion

The Student Assignment Organizer demonstrates the practical application of Android development concepts through assignment management, local storage, event-driven programming, progress tracking, and automatic deadline reminders.

The project progressed from an initial application concept to an Android APK build with documented functionality and a published GitHub portfolio.

The final portfolio includes the application source code, Android APK, ZIP package, download QR code, version changelog, formal outline report, investor presentation, and personal project reflection.

This project provided valuable experience in software development, problem-solving, testing, and professional documentation. It also established a foundation for future application improvements and expanded functionality.

## References

MIT App Inventor. (n.d.). *Storage components*. https://ai2.appinventor.mit.edu/reference/components/storage.html

Zimmerman, B. J. (2002). Becoming a self-regulated learner: An overview. *Theory Into Practice, 41*(2), 64–70. https://doi.org/10.1207/s15430421tip4102_2
