The import file used is text delimited format, and UTF-8 encoded.

The import file contains two columns:
|COLUMN ORDER|COLUMN HEADER|DESCRIPTION|REQUIRED|EXAMPLE|
|---------------|-------------|---------|----------|----------|
|1|COURSE_IDNUMBER|This is the Moodle Course ID Number. The ID number of a course is used when matching the results against the imported course and is not displayed anywhere to the user in Moodle. All course when imported using [moodle-tool_uploadexternalcontent](https://github.com/lushonline/moodle-tool_uploadexternalcontent) have an immutable COURSE_IDNUMBER|Yes|1b49aa30-e719-11e6-9835-f723b46a2688|
|2|USER_USERNAME|This is the Moodle Users username.|Yes|Student|
|3|USER_COMPLETED|This is the indicator if the the user has completed the course. 0 = Incomplete; 1= Completed. If set to 1, the user will be enrolled in course, the viewed status set to COMPLETION_VIEWED and completion status set to COMPLETION_COMPLETE. If set to 0, the user will be enrolled in course, the viewed status set to COMPLETION_VIEWED and completion status unchanged.|Yes|1|
|4|USER_SCORE|This is an INTEGER value between 0-100. If supplied a GRADEBOOK entry will be added.||81|

