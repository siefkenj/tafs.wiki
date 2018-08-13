This file outlines the request details for our API.

* <a href="#get">'get' request for the API</a>
  * <a href="#parameters">parameters for requests</a>
  * <a href="#url">URL and return values</a>
* <a href="#post">'post' request for the API</a>
  * <a href="#survey_setting">Surveys</a>
    * <a href="#update_survey_setting">Update the question choices, start_time and end_time for one survey</a>
    * <a href="#viewable_by_others">Allow the admin/prof to access the survey result</a>
    * <a href="#launch_survey">Launch Survey</a>
  * <a href="#user_setting">Users Settings</a>
    * <a href="#update_user_info">Update a particular user info</a>
  * <a href="#user_association">User Association</a>
    * <a href="#update_user_association">Update the profs/tas for one course/section</a>
  * <a href="#courses_sections">Courses/Sections</a>
    * <a href="#update_courses_sections">Update courses/sections for one term</a>
<h1 id="get">GET</h1>

<h2 id="parameters"> Parameters for Requests</h2>

Parameters | Description
------|------------
what* | `ENUM[ user_info, questions, surveys, course_pairings, tas, survey_results]`<br /> The type of data requested .
user_id* | (`string` \| `string1`,`string2`,... ) <br />user_id of the user requesting the data.
term | (`"all"` (default) \| `string` \| `string1`,`string1`,...)<br />Narrow the results to a specific term. `string` should be of the format `YYYYMM` where `MM` is `01` for winter term, `09` for fall term, `05` for summer term 1 and `07` for summer term 2.
course_code | (`string` \| `string1`,`string1`,...)<br />The course code.
target_ta | `string` <br /> user_id of the TA.
columns | `ENUM[ is_instructor, is_ta, is_section]` <br /> Specify the type of columns for spreadsheet.
department | `string` <br /> Department code.
section | `string` <br /> section_id of the requested section.
surveys | `string1`,`string2`,... <br /> List of survey ids.
include_photo | `bool` (default = `false`) <br /> Include photo with user information 

required for every request*

<h2 id="url"> URL and Return Values </h2>

## Courses and Sections
### Get Course, Section and TA Data

***

#### Ways to call:

  * `get_info.php?what=course_pairings&user_id=<user_id>&term=<term>&column=is_ta`
  * `get_info.php?what=course_pairings&user_id=<user_id>&term=<term>&column=is_instructor`
  * `get_info.php?what=course_pairings&user_id=<user_id>&term=<term>&column=is_section`

*term parameter is optional.*

Returns data to populate spreadsheet component. If term is not specified, all terms will be returned. If column is not provided and user is of type Admin, default columns will be instructors.

Data returned will be an unordered list of (course, instructor), (course, TA) or (TA, section) pairs.

## Survey Results
### Getting a List of TAs

***

#### Ways to call:

  * `get_info.php?what=tas&user_id=<user_id>&term=<term>&course_code=<course_code>`

**term and course are optional.**

Returns a list of TAs. If term is not provided, TAs for all terms are returned. If course is not provided, TAs for all courses are returned.

### Getting Survey Results

***

#### Ways to call:

  * `get_info.php?what=survey_results&user_id=<user_id>&term=<term>&target_ta=<user_id>&course=<course_code>&survey_id=<survey id list>`

_term and course are optional._

_Note: if user is of type TA, then target_ta can be excluded._

Returns surveys and results corresponding to TA

## Surveys
### Getting all surveys related to the user

***

#### Ways to call:
  * `get_info.php?what=surveys&user_id=<user_id>&term=<term>`

_term is optional._

Returns an unordered list of surveys.

#### Procedure in retrieving list of surveys:
 - Get user role from database (e.g. Instructor).
 - Get all surveys that have choices from one of the three choice tables that belong to the user targeted (e.g. For instructor T, surveys with course_survey_choice_id matching the choices_id in course_survey_choices table that belongs T are returned).
 - Return all surveys in the previous step AND all surveys with their choice column NULL and the lower level columns also NULL (e.g. surveys with both course_survey_choices AND ta_survey_choices NULL are returned for any instructor).

### Get Specific Survey Questions

***

#### Ways to call:
  * `get_info.php?what=surveys&user_id=<user_id>&survey_id=<survey_id>`

Returns an unordered list of questions and survey package.

#### Procedure in retrieving survey data:
 - Get all choices from the department, course and ta.
 - Retrieve the first 2 questions from Department choices, middle two from Course choices and last two from TA choices. If no questions are chosen from any level, it is overridden by the choices from the level above. `NULL` choices from department are replaced by default questions.
 - Open and closing times of the surveys are decided on the TA level



## Settings
### Getting User Data

***

#### Ways to call:
  * `get_info.php?what=user_info&user_id=<user_id>&include_photo=<bool>`
  * `get_info.php?what=user_info&user_id=<list of user_id>&include_photo=<bool>`

Returns name, photo and UTORid (user_id).


<h1 id="post">POST</h1>

<h2 id="survey_setting">Surveys</h2>

***

<h3 id="update_survey_setting"> Update the question choices, start_time and end_time for one survey</h3>

#### The url of this request:
  * `post_info.php?what=surveys&user_id=<user_id>&survey_id=<survey_id>&level=ENUM[dept, course, section]&action=ENUM[add_or_update, delete, branch]`

#### The body of the request:

provide in the request  | expect to get back from the response
------------------- | ------------------
content-type: application/json  &emsp;&emsp;&emsp;&emsp;<br/>{<br/>&emsp; &emsp; dept_survey_choices: null \| { <br/> &emsp; &emsp; &emsp; &emsp; department_name: string, <br/>  &emsp; &emsp; &emsp; &emsp; choices: [null \| int<question_id>],  <br/> &emsp; &emsp; &emsp; &emsp; (Note:  The choices array will obey the <br/> &emsp; &emsp; &emsp; &emsp;order from position 1 to 6) <br/> &emsp; &emsp;}, <br/>&emsp; &emsp; course_survey_choices: null \| {<br/> &emsp; &emsp; &emsp; &emsp; course_code: string,<br/> &emsp; &emsp; &emsp; &emsp; choices: [null \| int<question_id>], <br/> &emsp; &emsp;}, <br/> &emsp; &emsp; ta_survey_choices: null  \| {<br/> &emsp; &emsp; &emsp; &emsp; section_id: int, <br/>  &emsp; &emsp; &emsp; &emsp; choices: [null  \| int<question_id>], <br/> &emsp; &emsp;}, <br/>&emsp; &emsp; name: string, <br/> &emsp; &emsp; term: int <br/> &emsp; &emsp; default_survey_open: datetime, <br/> &emsp; &emsp; default_survey_close: datetime <br/>} | If it is a 500 or 404 error:<br/> { <br/>&emsp;&emsp;TYPE:"error", <br/> &emsp;&emsp; DATA: "<error_message>" <br/>} <br/> If the "POST" is successful: <br/> { <br/>&emsp;&emsp;TYPE:"success", <br/> &emsp;&emsp; DATA: {survey_package} <br/>}

***

<h3 id="viewable_by_others"> Allow the admin/prof to access the survey result</h3>

#### The url of this request:
  * `post_info.php?what=surveys&user_id=<user_id>&survey_id=<survey_id>&viewable_by_others=true/false`

#### The return value from the server

expect to get back from the response |
---------------------------------|
If it is a 500 or 404 error:<br/> { <br/>&emsp;&emsp;TYPE:"error", <br/> &emsp;&emsp; DATA: "<error_message>" <br/>} <br/> If the "POST" is successful: <br/> { <br/>&emsp;&emsp;TYPE:"success", <br/> &emsp;&emsp; DATA: [{<br/> &emsp; &emsp; &emsp; &emsp; "viewable_by_others": bool,  <br/>&emsp; &emsp; &emsp; &emsp; "survey_id": int <br/> &emsp; &emsp; }] <br/>} |

***

<h3 id="launch_survey"> Launch Survey (Generate Survey Instances)</h3>

#### The url of this request:
  * `post_info.php?what=launch_survey&user_id=<user_id>&survey_id=<survey_id>`

#### The return value from the server

expect to get back from the response |
---------------------------------|
If it is a 500 or 404 error:<br/> { <br/>&emsp;&emsp;TYPE:"error", <br/> &emsp;&emsp; DATA: "<error_message>" <br/>} <br/> If the "POST" is successful: <br/> { <br/>&emsp;&emsp;TYPE:"success", <br/> &emsp;&emsp; DATA: null <br/>} |

***

<h2 id="user_setting">User Setting</h2>

***
<h3 id="update_user_info"> Update a particular user info </h3>

#### The url of the request:
  * `post_info.php?what=user_info&user_id=<user_id>&action=ENUM[add_or_update, delete]`

#### The body of the request:

&emsp;&emsp;&emsp;&emsp; provide in the request &emsp;&emsp;&emsp;&emsp;   | expect to get back from the response
--------------------| -------------------
content-type: application/json  &emsp;&emsp;&emsp;&emsp; <br/>        {user_list:[{ <br/>&emsp;&emsp; user_id: string, <br/>&emsp;&emsp; name:string \| null, <br/>&emsp;&emsp;photo:string  \| null<br/>}, {}]} &emsp;&emsp;|  If it is a 500 or 404 error:<br/> { <br/>&emsp;&emsp;TYPE:"error", <br/> &emsp;&emsp; DATA: "<error_message>" <br/>} <br/> If the "POST" is successful:<br/> { <br/> &emsp;&emsp; TYPE: "success", <br/> &emsp;&emsp; DATA: [<br/> &emsp;&emsp;&emsp;&emsp;{ TYPE: "success", DATA: null }, <br/>  &emsp;&emsp;&emsp;&emsp; { TYPE: "error", DATA: "inadequate <br/> &emsp; &emsp; &emsp; &emsp;permissions"}  <br/>  &emsp;&emsp;&emsp;&emsp; {}, {},...(The order of the list of status<br/> &emsp; &emsp; &emsp; &emsp; will be the same order as the sent <br/> &emsp; &emsp; &emsp; &emsp;array)<br/> &emsp;&emsp;]<br/> }


<h2 id="user_association">User Association</h2>

***
<h3 id="update_user_association"> Update the profs/tas for one course/section</h3>

#### The url of the request:
  * `post_info.php?what=course_pairings&user_id=<user_id>&mode=user_association&action=ENUM[add_or_update, delete]`

#### The body of the request:

&emsp;&emsp;&emsp;&emsp; provide in the request &emsp;&emsp;&emsp;&emsp;   | expect to get back from the response
----------------------- | -------------------
content-type: application/json <br/>{association_list:[{&emsp;<br/> &emsp;&emsp;course:{ <br/> &emsp;&emsp;&emsp;&emsp; course_code: string, <br/>  &emsp;&emsp;&emsp;&emsp; title:string, <br/>  &emsp;&emsp;&emsp;&emsp; department_name: string, <br/>  &emsp;&emsp;&emsp;&emsp; term: string <br/> &emsp;&emsp; }, <br/> &emsp;&emsp; section: { <br/> &emsp;&emsp;&emsp;&emsp; term: string, <br/> &emsp;&emsp;&emsp;&emsp; section_code: string <br/> &emsp;&emsp;&emsp;&emsp; section_id: int \| null (null when <br/>&emsp;&emsp;&emsp;&emsp; inserting sections), <br/>&emsp;&emsp; }, <br/> &emsp;&emsp;user_id: string, <br/> <br/> }, {}, ..]} <br/> Note: There may be more than one <br/>profs/tas associated with that specific<br/> course/section. We just include one in <br/> each object which means that we just<br/> want to update a single prof/ta under <br/>that course/section one at a time.| If it is a 500 or 404 error:<br/> { <br/>&emsp;&emsp;TYPE:"error", <br/> &emsp;&emsp; DATA: "<error_message>" <br/>} <br/> If the "POST" is successful:<br/> { <br/> &emsp;&emsp; TYPE: "success", <br/> &emsp;&emsp; DATA: [<br/> &emsp;&emsp;&emsp;&emsp;{ TYPE: "success", DATA: null }, <br/>  &emsp;&emsp;&emsp;&emsp; { TYPE: "error", DATA: "inadequate <br/> &emsp; &emsp; &emsp; &emsp;permissions"}  <br/>  &emsp;&emsp;&emsp;&emsp; {}, {},...(The order of the list of status<br/> &emsp; &emsp; &emsp; &emsp; will be the same order as the sent <br/> &emsp; &emsp; &emsp; &emsp;array)<br/> &emsp;&emsp;]<br/> }


<h2 id="courses_sections">Courses/Sections</h2>

***
<h3 id="update_courses_sections"> Update courses/sections for one term </h3>

#### The url of the request:
  * `post_info.php?what=course_pairings&user_id=<user_id>&mode=courses_sections&action=ENUM[add_or_update, delete]`

#### The body of the request:

&emsp;&emsp;&emsp;&emsp; provide in the request &emsp;&emsp;&emsp;&emsp;   | expect to get back from the response
----------------------- | -------------------
content-type: application/json <br/>{association_list:[{&emsp;<br/> &emsp;&emsp;course:{ <br/> &emsp;&emsp;&emsp;&emsp; course_code: string, <br/>  &emsp;&emsp;&emsp;&emsp; title:string, <br/>  &emsp;&emsp;&emsp;&emsp;department_name: string, <br/>  &emsp;&emsp;&emsp;&emsp; term: string <br/> &emsp;&emsp; }, <br/> &emsp;&emsp; section: { <br/> &emsp;&emsp;&emsp;&emsp; term: string, <br/> &emsp;&emsp;&emsp;&emsp; section_code: string <br/>&emsp;&emsp;&emsp;&emsp; section_id: int \| null (null when <br/>&emsp;&emsp;&emsp;&emsp; inserting sections), <br/>  &emsp;&emsp; }, <br/> &emsp;&emsp;user_id: string<br/> }, {}, ..]} | If it is a 500 or 404 error:<br/> { <br/>&emsp;&emsp;TYPE:"error", <br/> &emsp;&emsp; DATA: "<error_message>" <br/>} <br/> If the "POST" is successful:<br/> { <br/> &emsp;&emsp; TYPE: "success", <br/> &emsp;&emsp; DATA: [<br/> &emsp;&emsp;&emsp;&emsp;{ TYPE: "success", DATA: null }, <br/>  &emsp;&emsp;&emsp;&emsp; { TYPE: "error", DATA: "inadequate <br/> &emsp; &emsp; &emsp; &emsp;permissions"}  <br/>  &emsp;&emsp;&emsp;&emsp; {}, {},... (The order of the list of status<br/> &emsp; &emsp; &emsp; &emsp; will be the same order as the sent <br/> &emsp; &emsp; &emsp; &emsp;array)<br/> &emsp;&emsp;]<br/> }


***