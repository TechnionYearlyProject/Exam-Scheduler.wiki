The Semester class contain all the relevant data of one semester, and provide the API to manipulate the courses, study programs, schedules and constraints of the semester.
## Overview
The Semester contain 4 types of entities that represent it:
* The `Study programs` are the possible programs in the faculty. Each program define which courses are mandatory to finish it, and the semester at which the course should be taken.
* The `Courses` are self-explanatory.
* The `Schedules` define an exam period, the dates at which it starts and it ends and the hours of each course exam during this period.
* The `Constraints` are a range of days that restrict the date where the course exam can be scheduled.

## Study programs methods
#### `addStudyProgram()`
Add a study program to the Semester.

Parameters:
* `program`: The name of the study program.

Exceptions:
* `StudyProgramAlreadyExist`: A study program with the same name already exists in the Semester.

#### `removeStudyProgram()`
Remove a study program to the Semester, and remove from all the courses in which semester it should be taken according to the study program.

Parameters:
* `program`: The name of the study program.


