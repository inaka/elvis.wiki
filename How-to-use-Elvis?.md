Adding Elvis to check your repository is extremely simple, just follow these steps:

1. Visit the Elvis website [here][website]. 
2. Login with your GitHub account.
3. For each repository you want checked by Elvis, press the button that activates the service.
4. Done.

This will make Elvis monitor the contents of every pull request on those repositories, adding comments to those lines that break any of the rules that are configured for them. This is what an elvis comment looks like:

![elvis comments][screenshot]

Elvis is free of charge for *public* repositories, while using it on *private* repositories involves a small anual fee. For more details on pricing information please visit the [website][website].     

## Configuration

Elvis can be configured for each repository by specifying an `elvis.config` file in its root directory. The format and available options in this file can be found in the project's [GitHub repository][gh-repo].

## Activation

Upon activation there are a couple of operations performed on each repository. When it is a public repository a service is added as a GitHub [webhook][webhook]. On the other hand if it is private then a couple more additional things will happen depending on wether the owner is an organisation or a regular user.

For organisation repositories a *Services* team will be created and the *elvisci* user will be added to that team, so that it can comment and access the contents of the repository. For regular user repositories, the *elvisci* user is added as a collaborator. 

 [website]: http://elvis.inakalabs.com/
 [webhook]: https://help.github.com/articles/creating-webhooks/
 [gh-repo]: https://github.com/inaka/elvis/
 [screenshot]: https://s3.amazonaws.com/uploads.hipchat.com/15025/880289/ltcQf3ZfaSK4g0k/Screen%20Shot%202014-11-21%20at%201.07.39%20PM.png