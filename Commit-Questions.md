* [Last commit on a repository](#last-commit-on-repository)
* [Last x commits on a repository](#last-x-commits-on-repository)
* [User's last commit on a repository](#users-last-commit-on-repository)
* [Time of user's last commit on a repository](#time-users-last-commit-repository)
* [Number of commits by user on repo](#number-commits-user-repo)
* [User's last x commits](#Users-last-x-commits)
* [Last person to commit on a repository](#last-person-commit-on-repository)

---

## [Last commit on a repository](#last-commit-on-repository)

**Intent Name:** 'lastCommit'  
**Entities involved:** 'commit'  
**GitHub Code:**
```
var github = new GitHubClient(new ProductHeaderValue("GitBot"));
var commits = await github.Repository.Commit.Get(repoOwner, repoName, "master");
 gitbotResponse = ($"The last commit was at {commits.Commit.Committer.Date.TimeOfDay} on {commits.Commit.Committer.Date.Day}/{commits.Commit.Committer.Date.Month}/{commits.Commit.Committer.Date.Year} by {commits.Commit.Author.Name}: \"{commits.Commit.Message}\"");
```  
**Unique Utterances**
* What is the last commit of `<repo>`?
* the last commit `<repo>`
* The last commit of `<repo>` is what
* Show me the last commit of `<repo>`
* Tell me the last commit of `<repo>`
* Get the last commit of `<repo>` for me
* Display the last commit of `<repo>`
* commit of `<repo>` the last time 
* give me `<repo>`'s last commit
* represent the last commit of `<repo>`

---

## [Last x commits on a repository](#Last-x-commits-on-repository)
**Intent Name:** 'lastNumberOfCommitsOnRepo'  
**Entities involved:** 'repoOwner', 'repoName'  
**GitHub Code:**
```
var github = new GitHubClient(new ProductHeaderValue("GitBot"));
var commits = "";
gitbotResponse = ($"Here are the last {number} commits on {repoOwner}/{repoName}:{commits}.");
```  
**Unique Utterances**
* What are the last `<number>` commits on `<repo>`?
* The last `<number>` commits on `<repo>`
*  `<repo>`'s last `<x>` commits
* Show me the last `<x>` commits on `<repo>`
* Tell me the last `<x>` commits on `<repo>`
* Get the last `<x>` commits on `<repo>`for me
* Display the last `<x>` commits on `<repo>`
*  `<repo>`'s last `<x>` commits are what
* Tell me `<repos>`'s last `<x>` commits 
* Represent `<repos>`'s last `<x>` commits for me

---
## [User's last commit on a repository](#user-last-commit-on-repository)

**Intent Name:** 'lastCommit'  
**Entities involved:** 'commit'  
**GitHub Code:**
```
var github = new GitHubClient(new ProductHeaderValue("GitBot"));
var commit = "";
gitbotResponse = ($"The last commit made by {user} on {repoOwner}/{repoName} was: {commit}");
```  
**Unique Utterances**
* What was `<user>`’s last commit on `<repo>`?
* the last commit `<repo>` by `<user>`
* `<user>`'s last commit of `<repo>` is what
* Show me `<user>`'s last commit of `<repo>`
* Tell me the last commit of `<repo>` of `<user>`
* Get the last commit of `<repo>` by `<user>` for me
* Display `<user>`'s last commit of `<repo>`
* `<user>`'s last commit of `<repo>` the last time 
* give me `<repo>`'s last commit which created by `<user>`
* What was the last commit on `<repo>` made by `<user>`?

---

## [Time of the user's last commit on repo ](#time-users-last-commit-repo)

**Intent Name:** 'timeOfUsersLastCommitOnRepo'  
**Entities involved:** 'user'  
**GitHub Code:**
```
var github = new GitHubClient(new ProductHeaderValue("GitBot"));
var time = "";
gitbotResponse = ($"{time} is when {user} last commited on {repoOwner}/{repoName}.");
```
**Unique Utterances**
* When was `<user>`’s last commit on `<repo>`?	
* The last commit of `<user>` on `<repo>` is when
* Show me the time of `<user>`’s last commit on `<repo>`
* Tell me when did the `<user>` commit the last time
* when did `<user>`’s commit to `<repo>` the last time?	
* Represent the time of `<user>`’s last commit on `<repo>` for me
* `<user>`’s last commit on `<repo>` is when
* Get me the time of `<user>`’s last commit on `<repo>`
* Tell me `<user>`'s last commit on `<repo>` is at what time

---

## [Number of commits by user on repo ](#number-commits-user-repo)
**Intent Name:** 'numberOfCommitsByUserOnRepo'  
**Entities involved:** 'commit'  
**GitHub Code:**
```
var github = new GitHubClient(new ProductHeaderValue("GitBot"));
var total = "";
gitbotResponse = ($"{user} has made {total} commits on {repoOwner}/{repoName}.");
```  
**Unique Utterances**
* How many commits has `<user>` made on `<repo>`?	
* `<user>` made how many commits on  `<repo>`
*  The number of commits `<user>` made on `<repo>`
* Show me the number of `<user>`'s commits on `<repo>`
* Tell me the quantity of `<user>`'s commits on `<repo>`
* Get the number of `<user>`'s commits on `<repo> `for me
* Display the number of `<user>`'s commits on `<repo>`
*  `<user>`'s commits on `<repo>` has how many
* Tell me `<user>`'s has how many commits on `<repo>`
* represent `<user>`'s number of commits on `<repo>` 


---

## [User's last x commits](#User-last-x-commits)
**Intent Name:** 'lastNumberOfCommitsByUser'  
**Entities involved:** 'commit'  
**GitHub Code:**
```
var github = new GitHubClient(new ProductHeaderValue("GitBot"));
var commits = "";
gitbotResponse = ($"Here are the last {number} commits by {user} on {repoOwner}/{repoName}:{commits}.");
```  
**Unique Utterances**
* What is `<user>`'s last `<x>` commits?
* the last `<x>` commits of `<user>`
*  `<user>`'s last `<x>` commits
* Show me the last `<x>` commits of `<user>`
* Tell me the last `<x>` commits of `<user>`
* Get the last `<x>` commits of `<user>`for me
* Display the last `<x>` commits by `<user>`
*  `<user>`'s last `<x>` commits are what
* Tell me `<user>`'s last `<x>` commits 
* represent `<user>`'s last `<x>` commits for me

---

## [Last person to commit on a repository](#last-person-commit-on-repository)
**Intent Name:** 'lastPersonToCommit'  
**Entities involved:** 'commit'  
**GitHub Code:**
```
var github = new GitHubClient(new ProductHeaderValue("GitBot"));
var commits = await github.Repository.Commit.Get(repoOwner, repoName, "master");
gitbotResponse = ($"The last person to commit on {repoOwner}/{repoName} was {commits.Commit.Committer.Name}");
```  
**Unique Utterances**
* What is the last person to commit of `<repo>`?
* the last person to commit `<repo>`
* who made the last commit of `<repo>`
* Show me the person committed to `<repo>` last time
* Tell me who committed to `<repo>` last time
* Get the last person that committed to `<repo>` for me
* Display the last person committed to `<repo>`
* Who commits to `<repo>` last time 
* Tell me the owner of the `<repo>`'s last commit
* represent the last person that committed to `<repo>`

---




