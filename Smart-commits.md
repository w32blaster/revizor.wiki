Revizor supports quite common technology, like "Smart Commits", also used in other tools dealing with CVS.

Smart commit - is a short commands, added to a commit message. When Revizor detects these commands, it automatically perfors some actions.

## Commands

Here is the short list of supported commands.

### Create a review

**+review reviewer1@email.com,reviewer2@email.com [end of line]** - when Revizor detects this command, it creates new review with current revision. The author will be the CVS committer, header and message will be extracted from the commit message. 

For example, a developer with email _max@company.com_ can commit the changeset to the Git/Mercurial and leave this message (regarding [common rules for commit messages](http://git-scm.com/book/ch5-2.html#Commit-Guidelines)):

````
"Fix the broken layout

Within this commit I repaired the broken layout on the
user settings page. 
+review john@company.com, alice@company.com"
````

When Revizor pulls this commit, it automatically will create an review with these details:

* **header**: "Fix the broken layout"
* **description**: "Within this commit I repaired the broken layout on the user settings page."
* **author**: _max@company.com_ (if this user does not exist in the Revizor system, the upcoming review will be ignored!)
* **reviewers**: _john@company.com_ and _alice@company.com_. If these users do not exist in the Revizor, then a review will be created without reviewers

### Associate with 