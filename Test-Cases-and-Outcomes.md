## Unit Tests

Our unit tests are divided into four groups, to represent the four main features of the program. Each feature is tested using at least three test cases.

### Account Creation & Login

[Link to Test File](https://github.com/ManishKansana/reConnect/blob/main/userLogin.test.js)

TC1: User Login ("user", "password")

TC2: Password with Special Symbols ("user", "!password*_")

TC3: Password with Numbers ("user", "12345")

TC4: Password with Numbers and Letters ("user", "4pass4")

TC5: Username with Special Symbols ("!*_", "password")

TC6: Username with Numbers ("12345", "password")

TC7: Username with Numbers and Letters ("7user7", "password")

TC8: Case Sensitivity for Password ("user", "Password")

TC9: Case Sensitivity for Username ("User", "password")

TC10: Passing an Integer for Password ("user", 12345)

TC11: Passing an Integer for Username (12345, "password")

### Friend Requests

[Link to Test File](https://github.com/ManishKansana/reConnect/blob/main/friendRequest.test.js)

TC1: Accepting a Friend Request

TC2: Declining a Friend Request

TC3: Attempt to Remove a Non-friend from Friends List

### Creating Posts

[Link to Test File](https://github.com/ManishKansana/reConnect/blob/main/createPost.test.js)

TC1: Create a New Post with a Unique Post ID

TC2: Create Multiple New Posts with Unique Post IDs

TC3: Create Multiple New Posts with Different User IDs

### Post Interaction

[Link to Test File](https://github.com/ManishKansana/reConnect/blob/main/postinteraction.test.js)

TC1: Adding a Comment ("this is a new comment")

TC2: Liking a Post

TC3: Sharing a Post

OUTCOMES:

Our unit test framework (Jest) does not output a detail summary of exact test outputs. However, all unit tests pass and expected outputs can be viewed within the test case code files. Below is a screenshot of the summary upon running all unit tests.

![image](https://github.com/ManishKansana/reConnect/assets/113923272/d4eacbb4-19ed-4004-bda3-29c4762626cd)


## Acceptance Tests

Please see [Issue #27](https://github.com/ManishKansana/reConnect/issues/27) for details on our acceptance tests and outcomes.