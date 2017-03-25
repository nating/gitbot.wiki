<img src="https://github.com/nating/gitbot/blob/master/docs/assets/wiki/how-gitbot-works.png" width="600">

GitBot makes use of a few different services to answer all of you questions.

GitBot is a Microsoft Bot Framework Chatbot. His code is hosted on Azure. He uses LUIS to understand the meaning of the messages you send him, and once he understands he uses the GitHub API to retrieve the information you're looking for. 

## Flow
1. Message gets sent by user.
2. Bot Framework points message toward Azure.
3. Code on Azure forwards message to LUIS.
4. LUIS responds with JSON understanding of message.
5. Code on Azure queries GitHub API with intent and entities of message.
6. GitHub responds with required information.
7. Code on Azure creates response message for user.
8. Bot Framework points response back to user.

## Components

### Microsoft Bot Framework
The [Microsoft Bot Framework](https://dev.botframework.com/) is the glue that holds all of GitBot together. The Bot Framework takes care of hooking his code up to all of the platforms that support him. When a message is sent to GitBot from one of the supported platforms, the Bot Framework makes sure that it gets sent to his code on Azure.

### Azure
[Azure](https://azure.microsoft.com/) is where GitBot lives. GitBot has keys that connect Azure to the Bot Framework, so that they can interact with each other. The main workings of GitBot go on there.

### LUIS
When GitBot gets a message, he uses [Microsoft's Language Understanding Intelligence Service](https://www.microsoft.com/cognitive-services/en-us/language-understanding-intelligent-service-luis) to understand what the message means. The message is sent to an endpoint for his specific LUIS that understands messages about GitHub, Users, Repositories etc. The endpoint sends back a JSON to GitBot with what the likely *intent* of the message is and what *entities* (user/repoOwner/repoName) are present in the message. GitBot uses the information in the JSON he gets back to know what to do to respond to the message properly.

### GitHub API
When GitBot knows what information you are looking for, he uses the [GitHub API](https://developer.github.com/v3/) to get it for you. GitBot uses [Octokit](https://github.com/octokit/octokit.net) to make it easier to interact with GitHub.