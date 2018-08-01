## <b>This page contains instructions about how to use this website for different roles</b>

### direction link:

* <h4 href="#admin">Administrator</h4>
* <h4 href="#instructor">Instructor</h4>
* <h4 href="#ta">TA</h4>
* <h4 href="#student">Student</h4>

<h2 id="admin">1. Administrator:</h2>

#### Admin user story 1 

Andrew is the administrator for the Math department. Andrew wants to setup user data at the beginning of a new semester and set up the master surveys for the Math department.

First Andrew needs to load the course association data to ensure the course assignments are correct
* on default page, click `import data` button
  * modal with file upload button & option to download example spreadsheet 
  * select spreadsheet file to upload
  * data appears in Hands-on-Table

Then Andrew needs to verify the data he uploaded is correct, and can update course associations manually
* scoll through table to correct data
  * click `edit table`
    * click any cell in the spreadsheet to replace user/course information 

Finally, after assuring course association data is correct, Andrew now starts making the first master survey for the Math Department.
  * Clicks on `Surveys` button on the left menu bar
  * Default master surveys appears on screen
  * Click `clone` button beside default master survey to duplicate a new Department survey
  * Click `edit` button beside the newly created master survey
    * Set Survey Questions
      * 6 default survey questions appears on screen
      * Click &otimes; beside a question
      * Modal appears to allow replace current selected question with a backup question 
      * Click `finish` to exit Modal
      * Click up and down arrows to adjust question order
    * Set survey release and end time
      * Type into input box to manually set survey release and end time
    * Click `finish` button at the bottom of the page to finish survey setting 

After survey end-time has reached, Andrew now can view the survey results the TAs under Math Department for which they are given access to.
 * Click on `Results` button on the left menu bar
 * A list of TAs under the Math Department who have given access to Andrew are shown on the page along with their survey summary results
 * Click on a TA to view more details of the survey results
   * A list of Survey summary results are shown on the page for all questions with numerical results 
   * To see all text based questions
     * Click onto a specific survey summary to display text/comment questions as a drop-down.

<h2 id="instructor">2. Instructor:</h2>
Daniel is an instructor for CSC309, and Daniel wants to ensure that the sections and TAs assignments for his courses are correct at the beginning of the term. Additionally, Daniel wants to setup the survey for his own course.

First, Daniel wants to verify TA associations
* on default page, look through Hands-on-Table to ensure TA assignments are correct
  * scoll through table to correct data
  * click "edit table"
    * click any cell in the spreadsheet to replace user/section information 

Now Daniel wants to setup the survey for CSC309
  * Clicks on "Surveys" button on the left menu bar
  * Sees Department surveys from the Computer Science Department
  * Click `clone` button beside Department survey to duplicate a new Course survey
  * Click `edit` button beside the newly created Course survey
    * Set Survey Questions
      * 6 default survey questions appears on screen
      * Click &otimes; beside a question
      * Modal appears to allow replace current selected question with a backup question 
      * Click `finish` to exit Modal
      * Click up and down arrows to adjust question order
    * Set survey release and end time
      * Type into input box to manually set survey release and end time
  * Click `finish` button at the bottom of the page to finish survey setting 

After survey end-time has reached, Daniel now can view the survey results of his TAs for which they are given access to.
 * Click on `Results` button on the left menu bar
 * A list of TAs under CSC309 who have given access to Daniel are shown on the page along with their survey summary results
 * Click on a TA to view more details of the survey results
   * A list of Survey summary results are shown on the page for all questions with numerical results 
   * To see all text based questions
     * Click onto a specific survey summary to display text/comment questions as a drop-down.



<h2 id="ta">3. TA:</h2>

Richard is the TA for LEC0101 for CSC309. Two weeks into classes, Richard wants to see how his students feel about him. So Richard needs to setup and sends out surveys to his students.

- Login
  * TA login
  * Once logged in, enter TA dashboard page

- TA Dashboard Page
  * Displays:
    * User data
      * Edit button to edit user data
    * Courses
      * Displays course and section data.
      * Display summary widget
      * Button to view old course results
      * Button to edit/launch surveys for current courses

- Survey Setup
  * A wrapper will be displayed around every survey and survey instance. A header will differentiate between survey and survey instance.
    * For surveys, launch, clone, edit buttons are displayed beside survey summary.
    * For survey instances, clone and toggle to allow access will be displayed beside survey summary.
  * Toggle access to authorize instructor and admin access to results.
  * Click `clone` button beside Course survey to duplicate a new survey for himself
  * Click `edit` button beside the newly created survey
  * Modal dialog appears to set Survey Questions
    * 6 default survey questions appears in Modal
    * To change question
        * Click x beside question to remove question
        * Question content is replaced with drop down menu which defaults to "no question".
        * If TA wants to select a question, select question from dropdown box.
    * To change order of question
        * Click up and down arrows to adjust question order
    * Set survey release and end time
    * Type into input box to manually set survey release and end time
    * Click `finish` button at the bottom of the page to finish survey setting 

- Send out survey
  * Clicks on "Surveys" button on the left menu bar
  * Sees list of surveys for CSC309
  * beside the surveys that he setup himself, click `release` to launch modal 
  * Modal displays start(release date) which is a date picker and duration
  * Click allow access toggle to allow instructor and admin access to results.
  * Click "Schedule" to release survey

After survey end-time has reached, Richard now wants to view the feedback given by his students.
 * Click on `Results` button on the left menu bar
 * A list of Survey summary results are shown on the page for all questions with numerical results
 * A download button is available to download each survey result in CSV format
 * To see all text-based questions
   * Click the down-arrow of a specific survey summary to display text/comment questions as a drop-down.
 * Click on `Allow Access` button beside each survey summary result to give professor/admin access to the results.

<h2 id="student">4. Student: </h2>

student A is invited to do a survey to provide feedback to his TA. He receives an email including a link inside directing to the online TA feedback system. 

- Ensure the correct TA is being reviewed
  * Check section attending and selected TA
  * Enter override token into input box to change TA
  * Click `proceed` to start answer survey

- Check if student has already filled out survey
  * If the student has already filled out a survey for the specified survey id, the student landing page tells  
    user they have already filled out a survey.
    * Student can push "Retake Survey" to retake the survey for the selected TA
    * Student can enter new override token to take another survey

- Fill out survey
  * Answer survey questions displayed on the page
  * Click `submit` when finished