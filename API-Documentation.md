This file outlines the request details for our API.

* <a href="#get">'get' request for the API</a>
  * <a href="#parameters">parameters for requests</a>
  * <a href="#url">URL and return values</a>
* <a href="#post">'post' request for the API</a>
  * <a href="#surveys">Surveys</a>
  * <a href="#user_setting">Users Settings</a>
  * <a href="#user_association">User Association</a>
  * <a href="#courses_sections">Courses/Sections</a>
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

  * `get_info.php?what=survey_results&user_id=<user_id>&term=<term>&target_ta=<user_id>&course=<course_code>&surveys=<survey id list>`

_term and course are optional._

_Note: if user is of type TA, then target_ta can be excluded._

Returns surveys and results corresponding to TA

## Surveys
### Select Survey

***

#### Ways to call:
  * `get_info.php?what=surveys&user_id=<user_id>&term=<term>&role=<ENUM[ta,admin,prof]>`

_term is optional._

Returns an unordered list of surveys.

### Change Survey Questions

***

#### Ways to call:
  * `get_info.php?what=surveys&user_id=<user_id>&survey=<survey_id>`

Returns an unordered list of questions and survey package.

## Settings
### Getting User Data

***

#### Ways to call:
  * `get_info.php?what=user_info&user_id=<user_id>&include_photo=<bool>`
  * `get_info.php?what=user_info&user_id=<list of user_id>&include_photo=<bool>`

Returns name, photo and UTORid (user_id).


<h1 id="post">POST (In Progress)</h1>

<h2 id="surveys">Surveys</h2>
***
### Update the question choices, start_time and end_time for one survey

#### The url of this request:
  * `post_info.php?what=surveys&survey_id=<survey_id>`

#### The body of the request:

provide in the request | expect to get back from the response
------------------- | ------------------
content-type: application/json  &emsp;&emsp;&emsp;&emsp;<br/>{ <br/>&emsp;&emsp; question_array: [<br/>&emsp;&emsp;&emsp;&emsp;{<br/>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;question_id:int, <br/>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;content: string, <br/>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;question_type:string, <br/>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;position:int, <br/>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;locked: boolean<br/>&emsp;&emsp;&emsp;&emsp;}, <br/>&emsp;&emsp;&emsp;&emsp;{}, ...<br/>&emsp;&emsp;]<br/>&emsp;&emsp;survey_open:datetime, <br/>&emsp;&emsp;survey_close:datetime<br/>} | status:200

***


<h2 id="user_setting">User Setting</h2>

***
### Update a particular user info

#### The url of the request:
  * `post_info.php?what=user_info&user_id:<user_id>`

#### The body of the request:

provide in the request | expect to get back from the response
--------------------| -------------------
content-type: application/json  &emsp;&emsp;&emsp;&emsp; <br/>        { <br/>&emsp;&emsp;name:string, <br/>&emsp;&emsp;photo:string<br/>} &emsp;&emsp;| status: 200

<h2 id="user_association">User Association (In Progress)</h2>

***
### Update the profs for one course

#### The url of the request:
  * `post_info.php?what=course_pairings&user_id:<user_id>&columns=prof`

#### The body of the request:

&emsp;&emsp;&emsp;&emsp; provide in the request &emsp;&emsp;&emsp;&emsp;   | expect to get back from the response
----------------------- | -------------------
content-type: application/json <br/>{&emsp;<br/> &emsp;&emsp;course:{ <br/> &emsp;&emsp;&emsp;&emsp; course_code: string, <br/>  &emsp;&emsp;&emsp;&emsp; department_name: string, <br/>  &emsp;&emsp;&emsp;&emsp; term: string <br/> &emsp;&emsp; }, <br/> &emsp;&emsp; section: { <br/> &emsp;&emsp;&emsp;&emsp; term: string, <br/> &emsp;&emsp;&emsp;&emsp; section_code: string <br/> &emsp;&emsp; }, <br/> &emsp;&emsp;user_id: string, <br/> &emsp;&emsp; name: string <br/> } | status: 200
 
*** 
### Update the tas for one section

#### The url of the request:
  * `post_info.php?what=course_pairings&user_id:<user_id>columns=ta`

#### The body of the request:

&emsp;&emsp;&emsp;&emsp; provide in the request &emsp;&emsp;&emsp;&emsp;   | expect to get back from the response
----------------------- | -------------------
<?php
/**
 * This file contains functions that returns sql queries for GET requests
 * according to the API documentation.
 */

/**
 * Returns sql query that returns an unordered list of questions.
 *
 * @return String A sql command that returns an unorderedlist of questions.
 */
function gen_query_questions()
{
    return "SELECT question_id, answer_type, content FROM questions;";
}

function gen_query_user_role()
{
    return "SELECT CASE WHEN is_admin = 1 THEN 'TRUE' ELSE 'FALSE' END AS is_admin,
    CASE WHEN is_instructor = 1 THEN 'TRUE' ELSE 'FALSE' END AS is_instructor,
    CASE WHEN is_ta = 1 THEN 'TRUE' ELSE 'FALSE' END AS is_ta
    FROM users WHERE user_id = :user_id;";
}
function gen_query_survey_responses()
{
    return "SELECT * FROM responses WHERE survey_instances_id = :survey_id;";
}
/**
 * Returns sql query that returns an unordered list of tas or instructors.
 * If $ta_list is true, a list of tas is returned. If $ta_list is false,
 * the returned list depends on column parameter in the url.
 *
 * For what=tas, term parameter sepcifies the term returned and course_code
 * sepcifies the course. term and course_code parameters are optional.
 *
 * For what=course_pairings, column parameter is required. term and course_code
 * are optional parameters.
 *
 * @param ta_list True if function call if for list of TAs
 * @return String A sql command that returns an unorderedlist of questions.
 */
function gen_query_course_associations($course_code, $term)
{
    $specify_course = "";
    if ($course_code) {
        $specify_course = "WHERE course_code=:course_code";
    }

    $specify_term = "";
    if ($term) {
        $specify_term = "WHERE sections.term=:term";
    }

    // Getting all users of the specified column type
    $instructor_list =
        "SELECT users.user_id, users.name FROM users " .
        "WHERE users.type=:column";

    // Getting all courses for the specified courses
    $courses =
        "SELECT courses.course_code, courses.title, courses.department_name " .
        "FROM courses $specify_course";

    // Getting all sections from the specified term
    $sections =
        "SELECT sections.section_id, sections.term, sections.section_code " .
        "FROM sections $specify_term";

    // Get user associations for user_id
    $user_courses =
        "SELECT user_associations.user_id, user_associations.course_code, " .
        "user_associations.section_id " .
        "FROM user_associations WHERE user_associations.user_id=:user_id";

    // Getting limiting courses from user_id based on sections
    $section_filted_courses =
        "SELECT t1.user_id, t1.course_code, t2.term, t2.section_code " .
        "FROM ($user_courses) t1 JOIN ($sections) t2 ON t1.section_id=t2.section_id";

    // Getting course information for the courses the user is authorized to see
    $authorized_courses =
        "SELECT t1.course_code, t1.title, t1.department_name, " .
        "t2.user_id, t2.term, t2.section_code " .
        "FROM ($courses) t1 JOIN ($section_filted_courses) t2 " .
        "ON t1.course_code=t2.course_code";

    // Getting all user associations for the courses associated with user_id
    $all_users_for_courses =
        "SELECT user_associations.user_id, " .
        "user_associations.course_code, user_associations.section_id, t1.department_name " .
        "FROM user_associations JOIN ($authorized_courses) t1 " .
        "ON t1.course_code=user_associations.course_code";

    // Get all user-types for courses from previous query
    $instructor_for_courses =
        "SELECT t1.user_id, t1.course_code, t1.section_id, t2.name, t1.department_name " .
        "FROM ($all_users_for_courses) t1 JOIN ($instructor_list) t2 ON t1.user_id=t2.user_id";

    // Limiting results based on specified section
    $return_query =
        "SELECT DISTINCT t1.user_id, t1.course_code, t1.name, t2.term, t2.section_code, " .
        "t1.department_name FROM ($instructor_for_courses) t1 JOIN ($sections) t2 " .
        "ON t1.section_id=t2.section_id";

    return $return_query;
}

/**
 * Returns sql query to get user data. If include_photo is set to FALSE
 * then photos are not returned. In any other case, photos are returned.
 *
 * @return String A sql command that returns unordered list of user data
 */
function gen_query_user_info($include_photo, $list_of_users)
{
    $photo = "";
    if ($include_photo) {
        $photo = ", users.photo";
    }

    if ($list_of_users) {
        return "SELECT users.user_id, users.name$photo FROM users WHERE FIND_IN_SET(users.user_id, :user_id);";
    }
    return "SELECT users.user_id, users.name$photo FROM users WHERE users.user_id=:user_id;";
}

/**
 * Returns sql query to get data for survey results.
 * If no survey is select, then it returns all the results available for the
 * selected ta.
 *
 * @return String A sql command to get the requested data
 */
 function gen_query_surveys($role,$survey_id,$result){
     // var_dump($role);
     // var_dump($survey_id);
     // var_dump($result);
     if(!$survey_id){
         $user_to_survey = "";
         if($role["is_admin"] == "TRUE"){
             $user_to_survey = "SELECT survey_id, choices_id
             FROM users JOIN dept_survey_choices
             ON users.user_id = dept_survey_choices.user_id
             WHERE users.user_id = :user_id";
         }elseif ($role["is_instructor"] == "TRUE") {
             $user_to_survey = "SELECT survey_id, choices_id
             FROM users JOIN course_survey_choices
             ON users.user_id = course_survey_choices.user_id
             WHERE users.user_id = :user_id";
         }elseif ($role["is_ta"] == "TRUE") {
             $user_to_survey = "SELECT survey_id, choices_id, section_id
             FROM users JOIN ta_survey_choices
             ON users.user_id = ta_survey_choices.user_id
             WHERE users.user_id = :user_id";
         }else{
             $error = "invalid role";
             throw new Exception($error);
         }

        $survey_package = "SELECT user_to_survey.survey_id, surveys.name
                             FROM ($user_to_survey) user_to_survey JOIN surveys
                             ON user_to_survey.survey_id = surveys.survey_id;";
        if ($result) {
        $survey_package = "SELECT survey_instances.survey_instance_id, surveys.name
                             FROM ($user_to_survey) user_to_survey JOIN (surveys,survey_instances)
                             ON user_to_survey.survey_id = surveys.survey_id
                             AND survey_instances.survey_id = surveys.survey_id;";
        }
        return $survey_package;
    }

     //relate surveys to eachother with the parent attribute
     $survey_relationships = "SELECT t1.survey_id as ta_survey_id, t2.survey_id as course_survey_id,t3.survey_id as dept_survey_id
     FROM surveys as t1 JOIN (surveys as t2, surveys as t3)
     ON t1.parent_survey = t2.survey_id AND t2.parent_survey = t3.survey_id";

     //get the locked columns required by each role
     $locked_questions = "";
     $locked_columns = "course_number_locked,dept_number_locked";
     if($role["is_admin"] == "TRUE"){
         $locked_questions = "SELECT DISTINCT dept_survey_id as survey_id, choices_id, dept_survey_choices.number_locked as dept_number_locked
          FROM ($survey_relationships) survey_relationships JOIN dept_survey_choices
          ON dept_survey_id = dept_survey_choices.survey_id
          WHERE dept_survey_id = :survey_id AND dept_survey_choices.user_id = :user_id";
          $locked_columns = "dept_number_locked";
     }elseif ($role["is_instructor"] == "TRUE") {
         $locked_questions =  "SELECT DISTINCT course_survey_id as survey_id, course_survey_choices.choices_id, course_survey_choices.number_locked as course_number_locked, dept_survey_choices.number_locked as dept_number_locked
          FROM ($survey_relationships) survey_relationships JOIN (course_survey_choices,dept_survey_choices)
          ON course_survey_id = course_survey_choices.survey_id AND dept_survey_id = dept_survey_choices.survey_id
          WHERE course_survey_id = :survey_id AND course_survey_choices.user_id = :user_id";
     }elseif ($role["is_ta"] == "TRUE") {
         $locked_questions =  "SELECT ta_survey_id as survey_id, ta_survey_choices.choices_id, course_survey_choices.number_locked as course_number_locked, dept_survey_choices.number_locked as dept_number_locked
          FROM ($survey_relationships) survey_relationships JOIN (ta_survey_choices, course_survey_choices,dept_survey_choices)
          ON course_survey_id = course_survey_choices.survey_id AND dept_survey_id = dept_survey_choices.survey_id
          WHERE ta_survey_id = :survey_id AND ta_survey_choices.user_id = :user_id";
     }else{
         $error = "invalid role";
         throw new Exception($error);
     }

     // return survey info and question choices of a particular survey
     $survey_package = "SELECT surveys.survey_id, surveys.name, $locked_columns, choice1, choice2, choice3, choice4,
     choice5, choice6, surveys.default_survey_open as start_time, surveys.default_survey_close as end_time
     FROM ($locked_questions) locked_questions JOIN (choices,surveys)
     ON locked_questions.choices_id = choices.choices_id AND surveys.survey_id = locked_questions.survey_id;";

     if($result){
         //get survey_instances
         $available_survey_instance = "SELECT survey_instances.survey_instance_id, surveys.name, choices.choices_id, user_association_id, choice1, choice2,
         choice3, choice4, choice5, choice6, surveys.default_survey_open as start_time, surveys.default_survey_close as end_time
         FROM survey_instances JOIN (choices,surveys)
         ON survey_instances.choices_id = choices.choices_id AND surveys.survey_id = survey_instances.survey_id
         WHERE survey_instance_id = :survey_id";
         $user = "SELECT user_association_id FROM user_associations WHERE user_id = :user_id";
         $survey_package = "SELECT * FROM ($available_survey_instance) t1 JOIN ($user) t2 ON t1.user_association_id = t2.user_association_id;";
     }
     return $survey_package;
 }

<h2 id="courses_sections">Courses/Sections (In Progress)</h2>

***
### Update courses for one term

#### The url of the request:
  * `post_info.php?what=course_pairing&user_id:<user_id>`

#### The body of the request:

&emsp;&emsp;&emsp;&emsp; provide in the request &emsp;&emsp;&emsp;&emsp;   | expect to get back from the response
----------------------- | -------------------


***
### Update sections for one course 

#### The url of the request:
  * `post_info.php?what=course_pairing&user_id:<user_id>`

#### The body of the request:

&emsp;&emsp;&emsp;&emsp; provide in the request &emsp;&emsp;&emsp;&emsp;  | expect to get back from the response
----------------------- | -------------------

***