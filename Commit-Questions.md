* [Last commit on a repository](#last-commit-on-repository)
  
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
* What is the last commit?
* the last commit
* The last commit is what
* Show me the last commit
* Tell me the last commit
* Get the last commit for me
* Display the last commit
* commit of the last time
* give me the last commit
* represent the last commit

---
