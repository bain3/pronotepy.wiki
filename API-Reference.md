# `pronotepy`

Sorry guys, but my brain just doesn't want to use sphinx. So here you have my best attempt at making an API Reference.

## `dataClasses`

No docs written yet.

### `Absences`

Teachers only. Represents the absences in a class.
### `DataError`

Base exception for any errors made by creating or manipulating data classes.
### `Grade`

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



### `Homework`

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



### `IncorrectJson`

Bad json
### `Lesson`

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

Name of the group. None if the lesson is not in groups

`student_class` - ***StudentClass***

The class object of the students that are in the lesson. (teacher only)

`normal` - ***bool***

True if the lesson is normal (no outgoing, the teacher is present, isn't a detention, etc...)

#### `absences()`

Teachers only. Get the absences from the lesson.


### `Period`

Represents a period of the school year. You shouldn't have to create this class manually.

`id` - ***str***

the id of the period (used internally)

`name` - ***str***

name of the period

`start` - ***datetime.datetime***

date on which the period starts

`end` - ***datetime.datetime***

date on which the period ends

`averages` - ***List[Subject]***

Get averages from the period.

`grades` - ***List[Grade]***

Get grades from the period.
### `StudentClass`

No docs written yet.

### `Subject`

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



### `Util`

Utilities for the API wrapper
#### `get()`

Gets items from the list with the attributes specified.

##### Parameters

- `iterable : The iterable to loop over`

## `pronoteAPI`

No docs written yet.

### `Client`

A base PRONOTE client.
#### `lessons()`

Gets all lessons in a given timespan.
##### Parameters

- `date_from : The first date.`

- `date_to : The second date.`

#### `login()`

Logs in the user.
##### Parameters

- `username : Username`

- `password : Password`

#### `keep_alive()`

Returns a context manager to keep the connection alive. When inside the context manager,
it sends a "Presence" packet to the server after 5 minutes of inactivity from another thread.

### `ClientStudent`

PRONOTE client for student accounts.

`periods_` - ***str***

Periods.



#### `homework()`

Get homework between two given points.
##### Parameters

- `date_from : The first date.`

- `date_to : The second date.`

#### `lessons()`

Gets all lessons in a given timespan.
##### Parameters

- `date_from : The first date.`

- `date_to : The second date.`

#### `login()`

Logs in the user.
##### Parameters

- `username : Username`

- `password : Password`

#### `periods()`

Get all of the periods of the year.
### `ClientTeacher`

Teacher client. Not many uses yet.
#### `lessons()`

Gets all lessons in a given timespan.
##### Parameters

- `date_from : The first date.`

- `date_to : The second date.`

#### `login()`

Logs in the user.
##### Parameters

- `username : Username`

- `password : Password`

### `PronoteAPIError`

Base exception for any pronote api errors

***
Created by the horrible autodoc that i made, beacuse i didn't know how to use sphinx.