## Index of Acceptance Tests

###  Sprint 2
[Acceptance Test 1](#acceptance-test-1): Create a question<br/>
[Acceptance Test 2](#acceptance-test-2): Viewing questions<br/>
[Acceptance Test 3](#acceptance-test-3): Answering a question<br/>
[Acceptance Test 4](#acceptance-test-4): Voting on questions and answers<br/>
[Acceptance Test 5](#acceptance-test-5): Accepting an answer<br/>

### Sprint 3
[Acceptance Test 6](#acceptance-test-6): Suggesting a rewording of a question<br/>

### Sprint 4

## Acceptance Test 1
### Create a Question
This test shows whether a user can post a question.<br/>
Expected Result: The user can submit a question which will appear on the home page that others can answer.<br/><br/>
User Steps:<br/>
* The user logs into an account which takes them to the homepage
* The user clicks on the "Ask a Question" button 
* Then the user is taken to a page with two text boxes for question title and body
* The user enters the question title and body in their respective text boxes
* The user clicks the "Post your Question" button 
* Then the user is taken to the home page
* The user observes that their question in the list of the question

Actual Result: The user can submit a question and see their question on the homepage with the text that they input for the title.<br/><br/>
**PASSED**

## Acceptance Test 2
### View a question
This test shows whether a user can view a question.<br/>
Expected Result: The user can click on a question title on the homepage and view the full question title, body and answers.<br/><br/>
User Steps:<br/>
* The user navigates to the homepage
* The user clicks on one of the question titles displayed on the page
* Then the user is taken to a page which displays the question title, body, the answers, the votes and whether an answer is accepted

Actual Result: The user can click on a question and view the page containing all the details and answers to the question.<br/><br/>
**PASSED**

## Acceptance Test 3
### 
This test shows whether a user can post view a question.<br/>
Expected Result: The user can click on a question title on the homepage and view the full question title, body and answers.<br/><br/>
User Steps:<br/>
* The user navigates to the homepage
* The user clicks on one of the question titles displayed on the page
* Then the user is taken to a page which displays the question title, body, the answers, the votes and whether an answer is accepted

Actual Result: The user can click on a question and view the page containing all the details and answers to the question.<br/><br/>
**PASSED**

## Acceptance Test 4
###
This test shows that a user can upvote/downvote on a question/answer, but only once. The user must also be logged in.
<br/><br/>
User Steps:<br/>
* The logged-out user attempts to upvote or downvote on any question on the front page. No effect on votecount.
* The logged-out user clicks on any question.
* The logged-out user attempts to upvote or downvote on any answer. No effect on votecount.
* The user logs into the website.
* The user navigates on the webpage.
* The user upvotes any question. The votecount increases by one.
* The user tries upvoting again. The vote count should not change.
* The user downvotes the question, which should return the vote count to the original amount.
* The user downvotes again. The vote count reduces by one.
* The user tries downvoting again, the vote count should not change.
* The user clicks on any question.
* The user upvotes any answer. The votecount increases by one.
* The user tries upvoting again. The vote count should not change.
* The user downvotes the answer, which should return the vote count to the original amount.
* The user downvotes again. The vote count reduces by one.
* The user tries downvoting again, the vote count should not change.

Actual result: The user can only vote up or down once on any question/answer, and cannot do it while logged out.
<br/><br/>
**PASSED**

## Acceptance Test 5
###
This test shows that the user shall be able to accept only one answer to his or her question, without being able to accept another answer unless the original accepted answer is unaccepted.
<br/><br/>
User Story: 5

|Step|Test Data|Expected Outcome|Actual Outcome|Notes|Status|
|----|---------|----------------|--------------|-----|------|
|1. As an existing user, click on sign-in and enter a valid email address and password|email address and password|The user is signed in successfully|The user is signed in successfully||Pass|
|2. Click on a question written by the user with at least one answer, none of which are accepted|Question, array of answers|The question shall appear with a list of answers, none of which have the "Accepted" icon.|The question appears with a list of answers, none of which have the "Accepted" icon.||Pass|
|3. Click the Accept Answer button next to the answer that should be accepted.|Answer 2|The button shall turn green| The button turns green||Pass|
|4. Attempt to click the Accept Answer button next to another answer.|Answer 2|Nothing should happen.|Nothing happens.||Pass|
|5. Click on the Accept Answer button once more on the answer that is already accepted.|Answer 1|The answer shall no longer be accepted.|The answer is no longer accepted.||Pass|
|6. Click on the Accept Answer button on any other answer.|Answer 2|The answer shall be accepted.|The answer is accepted.||Pass|

**PASSED**