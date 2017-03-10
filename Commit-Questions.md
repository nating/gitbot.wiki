* [Last commit on a repository](#last-commit-on-repository)
* [Last person to commit on a repository](#last-person-commit-on-repository)
---

## [Last commit on a repository](#last-commit-on-repository)

**Intent Name:** 'commitLast'  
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

## [Last person to commit on a repository](#last-person-commit-on-repository)
**Intent Name:** 'commitLastPerson'  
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


