# Summary
...



## Users

### Option 1
Classes
* Abstract User
* Staff extends User
* Student extends User
* Leader extends Student

Pros: makes authorization of methods easy and understandable (they are private methods in each class) <br/>
Cons: what happens if a student becomes a leader? or a leader becomes a staff member?

### Option 2
Classes
* User
    * role/permissions field

Pros: easy to change the user's role and maintain continuity <br/>
Cons: the code for methods becomes much more confusing and methods require authorization checks





## Groups
...




## Security
...