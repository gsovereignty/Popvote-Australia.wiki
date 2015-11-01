# How We Work Together

Popvote is not simply software, it is a community. There are rules and guidelines that apply to the submission of patches so that being part of the community can be an enjoyable experience for everyone involved. These rules and guidelines are clearly described in the [Collective Code Construction Contract](https://github.com/gazhayes/popvote/wiki/Popvote-C4.1), known as the C4. The most recent version of this contact is C4.1. Please do take the time to read the C4.1 RFC, and/or the [line-by-line breakdown](#). The line-by-line breakdown also includes a worked example of making a patch, along with all appropriate commands.

# Language
Popvote is written in [Meteor](https://www.meteor.com/), a full-stack javascript environment, and also makes use of Python scripts for server-side database maintenance. 

# Github

If you're a developer, you're probably familiar with Github. If not, please [read about getting started with Github](http://readwrite.com/2013/09/30/understanding-github-a-journey-for-beginners-part-1).

The Popvote Github is located at <https://github.com/gazhayes/popvote>. A good place to start is cloning the Popvote project locally and browsing through/playing with the code while running locally. You can then fork the project and submit C4.1 compliant pull requests.

Popvote uses an evolved version of the Fork + Pull model known as the C4.1 which means that every change is tracked as an issue.

You can either:

* Define an issue for a problem and then propose your own patch, or wait for someone else to fix it, or
* Come immediately with a patch, and submit that as a pull request, without a separate issue.

An ideal description for an issue goes:

```
Problem: (describe the problem here)
Solution: (describe your solution here)
```

Solutions should be the **simplest** possible way to solve the problem and nothing more.

Please do not create issues for ideas, suggestions, wishes, or feature requests. Come with clear problems and plausible solutions.

You can tag an issue as "Critical" if you wish. However there are only two ways to solve an issue in Popvote:

* To work on it yourself and propose a patch;
* To wait.

If you would like to submit or fix problem, the issue list is at <https://github.com/gazhayes/popvote/issues>.