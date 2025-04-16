The determined prefix code for every use case in this project is GY.

# Training Sets
Training sets are a set of training items that an user must execute in a gym. We may have some kinds of training sets:

- Default Training Set or Fixed Training Set
    - You would do a fixed number of repetitions for a number of times. For example 3x12.
- Pyramid Training Set 
    - You would start with a number of repetitions and a weight. Then, you can increase the number of repetitions and lower the weight or you can lower the number of repetitions and increase the weight.
- Drop Set
    - You would start with a number of repetitions and a weight. It would lead you to failure. Then, you lower the repetitions and weight and keep going until you cannot make the training set anymore.

# Use cases
Template for describing a use case:
### [GY-X] Use Case Name
- Main Goal: Here you will describe what this use case will allow the user to execute through this use case.
- Main Scenario:
    1. Here you will describe in bullet points the main scenario.
- [Exception Scenario] Name:
    1. Here you will define from where the actor must be in order to trigger this scenario.
    2. Here you will describe the exeception scenario using bullet points.
### [GY-2] Login User
- Main Goal: The object of this use case is to allow the user to logging into their own account.
- Main Scenario:
    1. The anonymous user access the login page.
    2. The anonymous user fulfill the information needed.
       - username
       - password
    3. The anonymous user clicks on submit.
    4. The system validates the user credentials and returns the authentication token.
    5. The user is redirected to the home page.
- [Exception Scenario] Invalid credentials:
    1. The anonymous user clicked on submit with invalid credentails.
    2. The system validates the user credentails and returns an unauthorized exception.
    3. The system alerts the user of it.
    4. The anonymous user is able to try again.
### [GY-1] Register User
- Main Goal: The object of this use case is to allow the user to create their own account.
- Main Scenario:
    1. The anonymous user access the register page.
    2. The anonymous user fulfill the information needed.
       - username
       - password
       - confirm password
    3. The anonymous user clicks on submit.
    4. The system validates the user credential, create the user and persist it.
    5. The system sent CREATED response.
    6. The user see the modal with the success message.
    7. The user is redirected to the login page.
- [Exception Scenario] Username already exists:
    1. The anonymous user must be at 3.
    2. The system validates the user credential.
    3. The system sent UNPROCESSABLE ENTITY response.
    4. The user see "Username username_informed already taken. Please choose another." below the username input.
    5. The system highlights the input with the bad data.
    6. The user won't be able to click in submit until he fix the problem.
- [Exception Scenario] Invalid data provided:
    1. The anonymous user must be at 3.
    2. The system validates the user information.
    3. The system present the user with the error next to the incorrect field.
    4. The user won't be able to click in submit until he fix the problem.
- [Exception Scenario] Internal System Error:
    1. The user may be in any step.
    2. The user submits the form.
    3. The system returns Internal Server Error.
    4. The user is redirected to the Offline page.