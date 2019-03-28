Trello API Tests are created using MSTests and SpecFlow BDD framework with Gherkin Syntax. 
Easiest way to run the tests is executing them via Test Explorer Window of the solution in Microsoft Visual Studio.

Solution Consists of 2 projects: 
* **BoardService** project with methods interacting with Trello API and Models of Trello entities;
* **TrelloAPITest** project which contains SpecFlow scenarios and related steps.