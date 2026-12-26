# Phase I  - Requirements & ER Modeling
This section describes about the entities, their attributes and the relationships between the entities. ER diagram is also included at the end of the file. 


## List of Entities
|S.No|Entity Name|Description|Entity Type|
|----|-----------|-----------|-----|
|1|Student|Represents the student related details|Strong|
|2|Classroom|Represents the classroom details & building details|Strong|
|3|Employee|Represents Employee details|Strong|
|4|Course|Represents the Course details|Strong|
|5|Department|Stores the department details|Strong|
|6|Club|Stores the Club Details|Strong|
|7|Parents Info|Stores the parent details of the child|Weak|
|8|Examination|Stores the examination details|Strong|


## Entity - Student

|S.No|Attribute Name|Attribute Type|Notes|
|--|--|--|--|
|1|Registration Number|Key attribute|Unique identifier used to represent a student record|
|2|Student Name|Composite attribute|Compostie Attribute with First Name, Middle Name and Last Name as its attributes|
|3|DOB|Simple attribute|Represents the date of birth of the student|
|4|Age|Derived attribute|Calculated from the DOB attribute|
|5|Email|Multi-valued attribute|Can store personal or work email. Value>1|
|6|Phone|Multi-valued attribute|Can store multiple phone numbers|
|7|Gender|Simple attribute|Represents the gender of the student|
|8|Address|Multivalued and Composite attribute| Can store current address and permanent address. Composite sub-attributes for each address include H.No, Street Name, City, State|

## Entity - Classroom
|S.No|Attribute Name|Attribute Type|Notes|
|--|--|--|--|
|1|Classroom Number|Composite attribute|Consists of room number, floor number and building name|
|2|Classroom type|Simple attribute|Could be one of these values - lecture class, lab, club room, auditorium|


## Entity - Course
|S.No|Attribute Name|Attribute Type|Notes|
|--|--|--|--|
|1|Course_id|Key attribute|Denotes the course number. Used to identify a course|
|2|Course name|Simple attribute|Denotes the name of the course|

## Entity - Department
|S.No|Attribute Name|Attribute Type|Notes|
|--|--|--|--|
|1|Dept_id|Key attribute|Denotes the department id|
|2|Department name|Simple attribute|Stores the name of the department|

## Entity - Club
|S.No|Attribute Name| Attribute Type|Notes|
|--|--|--|--|
|1|Club_id|Key attribute|Denotes the club id|
|2|Club name|Simple attribute|Denotes the name of the club|
|3|Club domain|Simple attribute|Denotes the domain in which the club aims to work|

## Entity - Parents Info
|S.No|Attribute Name|Attribute Type|Notes|
|--|--|--|--|
|1|Mother's name|Simple attribute|Stores the name of student's mother|
|2|Mother's email|Simple attribute|Stores the email of student's mother|
|3|Mother's Phone|Simple attribute|Stores the contact number of student's mother|
|4|Mother's qualification|Simple attribute|Stores the qualification details of the student's mother|
|5|Mother's income|Simple attribute|Stores the income details of student's mother|
|6|Father's name | Simple attribute| Stores the name of student's father|
|7|Father's email|Simple attribute|Stores the email of student's father|
|8|Father's Phone|Simple attribute|Stores the contact number of student's father|
|9|Father's qualification|Simple attribute|Stores the qualification details of the student's father|
|10|Father's income|Simple attribute|Stores the income details of student's father|

## Entity - Examination 
|S.No|Attribute Name|Attribute Type|Notes|
|--|--|--|--|
|1|Exam_id|Key attribute| Stores the id number of the exam|
|2|Exam date|Simple attribute| Stores the date on which the exam was held|
|3|Subject|Simple attribute|Denotes the subject for which the exam was held|
|4|Max Marks|Simple attribute|Denotes the maximum marks possible for that exam|



# List of Relationships
|S.No|Relationship Name|Entities Involved|Description|Participation Type|Cardinality|
|--|--|--|--|--|--|
|1|Allocated|Classroom, Student|Represents the classroom allocation relation | Classroom (partial) - some classes can be empty. Student(Total) - every student needs to be allocated a base classroom. | 1: M|
|2|Teaches|Employee, Course| Represents the constraints on number of courses that can be taught|Only 'Professor' can teach. Each Professor teaches many courses. (Total participation as every professor should teach). Each course can be taught by many professors. (No self taught courses. So, every course must be taught. Therefore, total participation) | M:M
|3|Enrolled|Students, Course|Represents the constraints on number of courses a student can enroll|Each student can enroll in many courses. (Total).Every course can have many student enrollments | M:M|
|4|has HOD |Employee, Department|Represents the relationship between HoDs and Employees|Only a few employees can be a HoD (Partial) and every department needs an HoD (Total). | 1:1|
|5|Offered By|Course, Department|Represents the relationship between the course and the offering department|It is not mandatory for all students to be part of a club. (Partial for students. Every club has multiple people working for it (Total for clubs)|1:M|
|6|Membership|Student, Club|Represents the relationship between Students and the Clubs|Each student can be part of many clubs. But it is not mandatory for students to join clubs. |1:M|
|7|Scores and Grades|Student, Examination|Represents the relationship between Student and Examination|Each student writes many exams but not all students get to write exams (debarred / rusticated students. Therefore, Partial Participation) and every exam is written by multiple students. (Total participation)|M:N|
|8|is Child Of|Student, Parents info|Represents the relationship between Students and their Parents|Each student is now linked with only one link but toatal participation from girls|1:1


### Note
Please find the link to my ER diagram - 

![ER diagram](College-Database-ER-diagram.drawio.png)


