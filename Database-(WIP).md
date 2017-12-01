# General Structure
The main database of the program is divided between several directories. Each directory contains all the files related to a specific semester, and its name will be named under the following policy: **{year}_{semester}**, where:
1. **{year}** indicates the year of the semester (must be 4 digits).
2. **{semester}** can be either **winter**, **spring** or **summer**.

Example of legal directory name: `2017_winter`.

The directories will contain files using XML format:
* `study_programs.xml`: This file will list the several study programs of the faculty, such as "מסלול כללי ארבע-שנתי".
```XML
<programs>
	<program>מסלול כללי ארבע-שנתי</program>
	<program>מסלול כללי תלת-שנתי</program>
	<program>הנדסת תוכנה</program>
</programs>
```
* `courses.xml`: This file will list all of the courses to be scheduled in the semester's exam period. Each course is described by its course number, its course name and in which semester it appears in the different study programs.
```XML
<courses>
	<course>
		<course_id>104166</course_id>
		<name>אלגברה א</name>
		<semester program="מסלול כללי ארבע-שנתי">1</semester>
		<semester program="מסלול כללי תלת-שנתי">1</semester>
	</course>
	<course>
		<course_id>234114</course_id>
		<name>מבוא למדעי המחשב מ</name>
		<semester program="מסלול כללי ארבע-שנתי">1</semester>
		<semester program="מסלול כללי תלת-שנתי">1</semester>
		<semester program="הנדסת תוכנה">1</semester>
	</course>
</courses>
```
* `constraints.xml`: This file contain the several constraints added by the user that must be taken in account when generating an exam schedule. (Format TBD)
* `scheduleA.xml` and `scheduleB.xml`: Those files represent the output of the scheduling algorithm. (Format TBD)

# The Database Class
The program uses the Database class as a factory to create, load and save semesters. It essentially handle the XML parsing and writing of the files describes above, and the generation of Semester object. The Database class provide the following functions:
* `createSemester()`: Create a new semester directory in the database, copy the list of courses of the last semester existing in the database, and return a Semester object containing the list of courses.
* `loadSemester()`: Load the content of a semester directory into a Semester object, and return it.
* `saveSemester()`: Write the data of a Semester object into the corresponding directory in the database.
