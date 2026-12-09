# Student Assignment Organizer

## COM 437 – Android Development
### Module 5 – Android App Progress

**Student:** Srivishnu Somayajula  
**University:** Saint Leo University  
**Project Activity:** Submission 3  
**Current Version:** 1.5  
**Date:** December 9, 2026

## Project Overview

The Student Assignment Organizer is an Android application designed to help students organize assignments, quizzes, projects, and academic deadlines in one place.

As a Computer Information Systems student, I understand the challenges of managing assignments from multiple courses. My goal is to create a simple and accessible application that helps students manage academic responsibilities and track their progress.

Planning and monitoring progress are important aspects of self-regulated learning (Zimmerman, 2002). This application supports these practices through assignment organization and progress tracking.

## Project Objectives

- Organize assignments from multiple courses.
- Record assignment titles and deadlines.
- Store assignment information locally.
- Track upcoming and completed assignments.
- Provide visual and audio feedback.
- Support deadline reminder preferences.
- Maintain a simple and user-friendly interface.

## Development Tools

- MIT App Inventor
- Visual block-based programming
- Event-driven programming
- TinyDB local storage
- DatePicker
- Spinner
- ListView
- Clock
- Notifier
- Sound
- Canvas
- GitHub
- GitHub Wiki

MIT App Inventor provides a visual development environment that connects application components with programming logic (MIT App Inventor, n.d.-a).

## Previous Development Progress

During the previous modules, I established the project concept, identified the intended audience, planned the application interface, and researched Android development technologies.

My previous Wiki pages include:

1. Home – Project Introduction
2. App Design and Wireframe Instructions
3. Integrating Location-Based Services
4. Integrating SMS Messaging into Android
5. SQLite Database and Android App Development

These activities provided a foundation for developing the current application.

Location-based services, SMS messaging, and SQLite were explored during earlier activities but are not implemented in the current prototype. TinyDB was selected for local storage.

## Current Module 5 Development Progress

The application has progressed from an initial design to a functional prototype.

The following features have been implemented:

- Customized application logo.
- Welcome screen and user-friendly interface.
- Assignment title entry.
- Course selection.
- Calendar-based due-date selection.
- Assignment input validation.
- Multiple assignment management.
- Persistent local storage.
- Assignment completion functionality.
- Completed and upcoming assignment counters.
- Automatic form reset after saving.
- Completion confirmation messages.
- Completion sound.
- Reminder preference storage.

TinyDB provides persistent local storage that allows application information to remain available between sessions (MIT App Inventor, n.d.-b).

## Technical Challenges and Solutions

### Due-Date Selection

During initial testing, the calendar opened correctly, but the selected date was not displayed. This prevented assignments from being saved.

The date-selection logic was corrected to retrieve the selected month, day, and year directly from the DatePicker component.

After the correction, assignment deadlines were displayed and saved successfully.

### Assignment Completion

The application requires users to select an existing assignment before marking it as completed.

Testing confirmed that the selected assignment was removed from the upcoming list and the completed assignment counter increased correctly.

### Automatic Deadline Reminders

The application successfully stores reminder preferences. However, the automatic reminder notification did not appear during web testing.

Additional modifications introduced stability problems. Therefore, the stable working version was preserved, and automatic deadline notification improvements are planned for Module 8.

## Functional Testing Results

Testing was performed using MIT App Inventor's Test in Web environment.

| Feature | Result |
|---|---|
| Application interface and logo | Passed |
| Assignment title entry | Passed |
| Course selection | Passed |
| Due-date selection | Passed |
| Save Assignment | Passed |
| Multiple assignment storage | Passed |
| Upcoming assignment display | Passed |
| Mark as Completed | Passed |
| Progress counter | Passed |
| Automatic form reset | Passed |
| Reminder preference storage | Passed |
| Persistent storage in web preview | Passed |
| Completion sound | Passed |
| Automatic deadline notification | Pending |

During testing, the application successfully saved multiple assignments with different deadlines and reminder preferences.

The progress counter displayed two completed assignments and one upcoming assignment after completing a saved assignment.

The completion sound was also successfully verified.

## Version Changelog

The following version numbers represent project development milestones rather than published software releases.

| Version | Status | Development Updates |
|---|---|---|
| 1.0 | Previous | Initial project concept, purpose, and objectives |
| 1.1 | Previous | GitHub repository, Wiki, and technology research |
| 1.2 | Previous | Application interface, logo, and component design |
| 1.3 | Previous | Assignment management, TinyDB, and completion logic |
| 1.4 | Previous | Due-date correction and functional troubleshooting |
| 1.5 | Current | Module 5 testing, progress tracking, audio feedback, and documentation |
| 2.0 | Future | Reminder improvements, Android device testing, and final Module 8 submission |

## Project Documentation

The GitHub Wiki contains six pages documenting the application concept, research, design, development progress, testing results, and future improvements.

[View Complete Project Wiki](https://github.com/srivishnusomayajula/Student-Assignment-Organizer/wiki)

[View Module 5 Progress Report and Version Changelog](https://github.com/srivishnusomayajula/Student-Assignment-Organizer/wiki/Module-5---Android-App-Development-Progress-and-Version-Changelog)

## Application Source Code

The stable MIT App Inventor project version selected for this development milestone is:

`StudentAssignmentOrganizer_DateFixed.aia`

The project file can be imported into MIT App Inventor for further development and testing.

## Analysis and Lessons Learned

This project has helped me understand the relationship between application design, event-driven programming, data storage, and user interaction.

The due-date selection problem demonstrated that a visually complete interface does not necessarily guarantee correct application functionality.

I also learned the importance of testing individual features and preserving a stable working version before introducing additional changes.

GitHub supports organized software development by maintaining project files and documenting changes over time (GitHub, n.d.).

These experiences have strengthened my understanding of mobile application development, troubleshooting, persistent storage, and version control.

## Future Development Plans

Before the final Module 8 submission, I plan to:

- Improve automatic deadline reminder notifications.
- Perform additional Android device or emulator testing.
- Review application accessibility and usability.
- Verify final application stability.
- Complete final functional testing.
- Maintain updated GitHub documentation.
- Prepare the final application for submission.

## Conclusion

The Student Assignment Organizer has progressed from an initial concept to a functional application prototype.

The current version successfully supports assignment management, deadline selection, persistent storage, progress tracking, and multimedia feedback.

Although automatic deadline notifications require further development, the core application functionality has been successfully demonstrated.

The remaining development activities will focus on improving application reliability and preparing the final program for Module 8.

## References

GitHub. (n.d.). *About repositories*. https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories

MIT App Inventor. (n.d.-a). *MIT App Inventor*. https://appinventor.mit.edu/

MIT App Inventor. (n.d.-b). *Storage components*. https://ai2.appinventor.mit.edu/reference/components/storage.html

Zimmerman, B. J. (2002). Becoming a self-regulated learner: An overview. *Theory Into Practice, 41*(2), 64–70. https://doi.org/10.1207/s15430421tip4102_2
