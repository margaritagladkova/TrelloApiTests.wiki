## For each case Verify:
* Response status code, Response Message, Response Body
* Verify fields of the entity obtained
* Verify related entities affected (cards, lists, permissions etc)

# **CREATE**

# Positive cases
* Create Default Board (name only specified)
* Create Board with all possible Predefined Options. One case per option. (Combination of name as required parameter and one option for verification).
* Create Boards with Equal names

# Negative cases
* Create Board with name which does not meet length requirements (too long, too short)
* Create Board with wrong values for each of the the parameters (e)

