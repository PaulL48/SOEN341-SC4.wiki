## REST API Documentation Links

### Questions
* [Get all the questions](#GetQuestions)
* [Post a new question](#PostQuestion)
### Answers
* [Get all the answers to a question](#here)
* [Post an answer to the question](#here)
### Voting
* [Get a question's vote count](#here)
* [Post a vote for a single question](#here)
* [Get an answer's vote count](#here)
* [Post a vote for a single answer](#here)
### Accepting
* [Post an accepted answer](#here)
* [Post a remove accepted answer](#here)
### Additional Authentication 
* [Get if a user is authenticated](#here)
* [Get authenticated user's information (ex. name)](#here)

# REST API Documentation

baseURL = "/"

<a name="GetQuestions"></a> 
## Getting all the questions
**Url** : /questions

**Method** : GET

**params** : none

### Successful response

[ { id: Integer, title: String, author: String, question: String, created_at: String, resolved: Integer }, ...]

<a name="PostQuestion"></a> 
## Post a new question
**Url** : /ask

**Method** : POST

**data** :

 * title : Question title String 
 * question : The question that the user wants to ask
 * resolved : Boolean to manage if the question is resolved

### Successful response

 200 OK

