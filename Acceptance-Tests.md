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
This test shows whether a user can write and post a question when logged in.
<br/><br/>
User Story: 1

|Step|Test Data|Expected Outcome|Actual Outcome|Notes|Status|
|----|---------|----------------|--------------|-----|------|
|1. The user logs into an account which takes them to the homepage|Valid email and password|The user is logged in|The user is logged in||Pass|
|2. The user clicks on the "Ask a Question" button||Redirects the user to the Ask a Question page.|Redirected the user to the Ask a Question page.||Pass|
|3. Then the user is taken to a page with two text boxes for question title and body|Title and body fields|The fields can be modified by the user.|The fields can be modified by the user.||Pass|
|4. The user enters the question title and body in their respective text boxes|Title and body strings|The user can enter the title and body of his or her question.|The user can enter the title and body of his or her question.||Pass|
|5. The user clicks the "Post your Question" button||The question gets posted|The question gets posted||Pass|
|6. The user is taken to the home page||The user gets redirected to the home page, where the question appears|The user got redirected to the home page, where the question appears.||Pass|

**PASSED**

## Acceptance Test 2
### View a question
This test shows whether a user can view a question.
<br/><br/>
User Story: 2

|Step|Test Data|Expected Outcome|Actual Outcome|Notes|Status|
|----|---------|----------------|--------------|-----|------|
|1. The user navigates to the homepage||Directs user to the Home Page|Directed user to the Home Page|Allows guest users|Pass|
|2. The user clicks on one of the question titles displayed on the page||Directs user to the Question Page|Directed user to the Question Page|Allows guest users|Pass|
|3. The user is taken to a page with the Question details|Question ID|Displays the question title, body, the answers, the votes and whether an answer is accepted.|Displayed the question title, body, the answers, the votes and whether an answer is accepted.||Pass|

**PASSED**

## Acceptance Test 3
### Answer a question
This test shows that a user can answer a question that is not his own.
<br/><br/>
User Story: 3

|Step|Test Data|Expected Outcome|Actual Outcome|Notes|Status|
|----|---------|----------------|--------------|-----|------|
|1. The logged-in user clicks on a question that is not his own|Question ID|The user is redirected to the Question Page|The user was redirected to the Question Page|The question does not yet have an accepted answer|Pass|
|2. The user types his/her answer in the answer box below the question|String, answer|The text box is populated with the answer|The text box is populated with the answer||Pass|
|3. The user presses the button to submit his/her answer||The answer appears under the question|The answer appeared under the question||Pass|
|4. The user repeats steps 1-3, but with a question he/she wrote him/herself.||A pop-up shall appear telling the user they cannot answer their own question|A pop-up appeared telling the user they cannot answer their own question.||Pass|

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