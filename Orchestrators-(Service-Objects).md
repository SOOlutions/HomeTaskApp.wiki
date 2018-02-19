### Q: Should Orchestrators be allowed to use `new` internally?

About your thoughts on Transfer, it seems that Transfer is an orchestrator who is orchestrating the movement of funds between two accounts. So, his use of a `Withdrawal` and ` Deposit` is an implementation detail.

As long as no-one on the outside knows how he works, this is a good design.
From the tests, we can see that it is encapsulated.
We only test the results and invalid scenarios.