## For each case Verify:
* Response status code, Response Message, Response Body
* Verify fields of the entity obtained/created
* Verify related nested entities affected (cards, lists, permissions etc)
* Verify related entities which have Board as nested entity affected (organizations etc)

# **CREATE**

### # Positive cases
* Create Default Board (name only specified)
* Create Board with all possible Predefined Options. One case per option. (Combination of name as required parameter and one option for verification).
* Create Boards with Equal names

### # Negative cases
* Create Board with name which does not meet length requirements (too long, too short)
* Create Board with wrong values for each of the parameters (e.g. some random string for the boolean parameter)
* Try to connect Board to the non-existing Organization

# **READ**
### # Positive cases
* Create Default Board. Read Default Board by Id
* Create 2 Boards. Read both boards with same Request
* Read entities (lists, cards, labels, actions etc) related to the existing Default Board
* Read nested entities of the Board without these particular entities (E.g. read lists of the Board without lists)
* Read the Board as nested entity via e.g. Organization request

### # Negative cases
* Read Board with non-existing Id
* Read related nested entities of non-existing Board
* Read the Boards of non-related Organization
* Try to Read already deleted Board

# **UPDATE**
### # Positive cases
* Change Board name
* Change every possible Board Option. One case per every option.
* Change several options via same request.
* Change id of the related entities (e.g. Organization which has Board as a nested entity). Verify that Board and old Organization are not related via GET request from Organizations entity.
* Add new nested option. Verify that it becomes available via request

### # Negative cases
* Set name of the Board to Empty
* Send wrong values which do not match type for each of the parameters. One separate (!) case for each parameter
* Try to connect Board to the non-existing Organization
* Try to Update deleted Board

# **DELETE**
### # Positive cases
* Delete existing Board via Board Id. Verify that deleted Board cannot be accessed via connected entities (Organizations etc).

### # Negative cases
* Delete Board with non-existing Id

