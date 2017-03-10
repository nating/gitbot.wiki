* [Help](#help)
  
---

## [Help](#help)

**Intent Name:** 'help'  
**Entities involved:** none  
**GitHub Code:**
```
var github = new GitHubClient(new ProductHeaderValue("GitBot"));
var u = await github.User.Get(user);
var gitbotResponse = ($"{user}'s bio is \"{u.Bio}\".");
```  
**Unique Utterances**
* Help
* Help me
* What can you do?
* Show me your questions
* What do you know?
* Give me some help
* What are your abilities?
* Show me the way
* What is this?
* How does this work?
* What's the story here?

---