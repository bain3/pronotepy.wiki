# `pronotepy`
No docs yet.

## `Absences`

Teachers only. Represents the absences in a class.
## `Client`

A PRONOTE client.

`start_day` - ***datetime.datetime***

The first day of the school year

`week` - ***int***

the current week of the school year



### `current_periods()`

Get the current period(s).
### `homework()`

Get homework between two given points.
#### Parameters

- `date_from : The first date.`

- `date_to : The second date.`

### `keep_alive()`

Returns a context manager to keep the connection alive. When inside the context manager,
it sends a "Presence" packet to the server after 5 minutes of inactivity from another thread.
### `lessons()`

Gets all lessons in a given timespan.
#### Parameters

- `date_from : The first date.`

- `date_to : The second date.`

### `login()`

Logs in the user.
#### Parameters

- `username : Username`

- `password : Password`

### `periods()`

Get all of the periods of the year.
## `DataError`

Base exception for any errors made by creating or manipulating data classes.
## `Grade`

Represents a grade. You shouldn't have to create this class manually.

`id` - ***str***

the id of the grade (used internally)

`grade` - ***str***

the actual grade

`out_of` - ***str***

the maximum amount of points

`default_out_of` - ***str***

the default maximum amount of points

`date` - ***datetime.datetime***

the date on which the grade was given

`subject` - ***Subject***

the subject in which the grade was given

`period` - ***Period***

the period in which the grade was given

`average` - ***str***

the average of the class

`max` - ***str***

the highest grade of the test

`min` - ***str***

the lowest grade of the test

`coefficient` - ***int***

the coefficient of the grade

`comment` - ***str***

comment of the teacher



## `Homework`

Represents a homework. You shouldn't have to create this class manually.

`id` - ***str***

the id of the homework (used internally)

`subject` - ***Subject***

the subject that the homework is for

`description` - ***str***

the description of the homework

`done` - ***bool***

if the homework is marked done

`date` - ***datetime.date***

deadline



### `set_done()`

Sets the status of the homework.
#### Parameters

- `status : The status to which to change`

## `IncorrectJson`

Bad json
## `Lesson`

Represents a lesson with a given time. You shouldn't have to create this class manually.

!!If a lesson is a pedagogical outing, it will only have the "outing" and "start" attributes!!

`id` - ***str***

the id of the lesson (used internally)

`subject` - ***Subject***

the subject that the lesson is from

`teacher_name` - ***str***

name of the teacher

`classroom` - ***str***

name of the classroom

`canceled` - ***str***

if the lesson is canceled

`outing` - ***bool***

if it is a pedagogical outing

`start` - ***datetime.datetime***

starting time of the lesson

`group_name` - ***str***

Name of the group.

`student_class` - ***StudentClass***

Teachers only. Class of the students

`normal` - ***bool***

true if the lesson is "normal". No prof. absent etc.

`absences` - ***Absences***

Teachers only. Absence class for this lesson



## `Period`

Represents a period of the school year. You shouldn't have to create this class manually.

`id` - ***str***

the id of the period (used internally)

`name` - ***str***

name of the period

`start` - ***datetime.datetime***

date on which the period starts

`end` - ***datetime.datetime***

date on which the period ends

`grades` - ***List[Grade]***

Grades from the period

`averages` - ***List[Subject]***

List of subjects with the average and class_average attribute set.



## `Student`

Represents a class of students
`id` - ***str***

ID of the class

`name` - ***str***

name of the class



## `StudentClass`

Represents a class of students
`id` - ***str***

ID of the class

`name` - ***str***

name of the class



## `Subject`

Represents a subject. You shouldn't have to create this class manually.

`id` - ***str***

the id of the subject (used internally)

`name` - ***str***

name of the subject

`groups` - ***bool***

if the subject is in groups

`average` - ***str***

users average in the subject

`class_average` - ***str***

classes average in the subject

`max` - ***str***

the highest grade in the class

`min` - ***str***

the lowest grade in the class

`out_of` - ***str***

the maximum amount of points

`default_out_of` - ***str***

the default maximum amount of points



## `Util`

Utilities for the API wrapper
### `get()`

Gets items from the list with the attributes specified.

#### Parameters

- `iterable : The iterable to loop over`

### `prepare_json()`

Prepares json for the data class.


Created by the horrible auto-doc that i made, because i didn't know how to use sphinx.