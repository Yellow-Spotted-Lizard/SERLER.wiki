# Iteratively Understanding what to build (Requirements Management)

# Forecasting commitment deliverables and checking on progress (Planning and Monitoring)

# Thinking about what could go wrong and trying to avoid it happening or limit the impact if it does (Risk management)

# Working Collaboratively

### Daily communication and planning meetings help the team coordinate and collaborate

+ Daily communication helps all members of the team understand the objectives and scope of the entire system and function. If the project has been started, but the team does not understand the objectives and scope of the whole system and function, and does not reach a consensus on the requirements of the system and function, the direction of project development will gradually deviate with the passage of time. To make the team reach a consensus, we cannot do without the communication and cooperation of each role of the team.

+ Daily communication can promote team members to help each other and solve problems. A member of the team has a problem. He can ask for help in the team and save a lot of time. Team members can solve problems together and learn a lot from it.

+ Planning meetings can help teams plan and assign tasks for the next sprint. At the start of a new sprint, the team holds a planning meeting to plan the tasks to be completed in the sprint and assign them to different members.

### GitHub is useful for teamwork

In addition to hosting our code, the main attraction of GitHub is that it is a collaboration tool. 

+ Pull requests are a good way to contribute independently to the repository. Then we can send a pull request to merge our code changes.

+ Each repository can create GitHub wiki, making it easy to put source code and documents in the same repository. We use GitHub Wiki to store our files and data, such as team agreement.

### Involve all team members in the meeting

At team meetings, if everyone is involved in the discussion, we are more likely to reach a consensus. 

+ From the first meeting, we reached a consensus that participation is not only welcome, but also an integral part of the decision-making process.

+ We would like to thank each team member for every participation. Each of us will respond accordingly to show that we have heard and understood each other's contributions, such as "I'm glad you asked this question" or "this is a good proposal" to praise others. In addition, team members also use some non-verbal ways such as eye contact and nodding to thank team members for their participation.

### Working with no team roles

Our main purpose is to learn and practice, so everyone is not limited to a specific role. Each team member can play any role, including project manager, developer, tester and scrum master. This means that everyone on the team can write user stories, code, test and even organize meetings. For example, if a member of the team needs help from other members on some work, he or she may need face-to-face communication. Then he or she can suggest a team meeting.

### The team agreed on the decision

We clearly know that in order to reach an agreement, the team must have a discussion guideline or guidance. Therefore, at the first meeting, we agreed on a set of guidelines for making decisions:

+ Listen to others
+ Don't interrupt.
+ Ask clear questions
+ Welcome new ideas
+ No personal attack
+ Treat every contribution as valuable

We adopt consensus based group decision-making method to reach consensus on decision-making. Consensus based group decision-making is a cooperative process, in which each of us proposes or supports a decision that best suits the whole team. The group discusses as many alternatives as possible until all team members agree on a "final" solution, even if it's not everyone's favorite.

### Dealing with conflicts and disagreements in the team

When there is a conflict or disagreement in the team due to a decision or proposal, we will listen to each other's opinions, give each other enough time to express their opinions, and then give our own opinions or opinions accordingly. Try each other's proposals in a friendly manner. In fact, team members are making progress in dealing with conflicts and disagreements.

### Team agreement is useful for team collaboration

The use of team agreements improves our communication and collaboration efficiency, reduces communication costs and errors and misunderstandings, and ultimately brings us efficient team work. 

For example, face-to-face meetings. Our team agreement provides for at least two face-to-face meetings in a sprint: sprint planning and sprint review. This agreement saves us the energy to discuss the meeting time and purpose.

We also have an agreement about user stories. The team decides which stories to develop in the current sprint based on the story priority. This agreement allows each team member to have a clear understanding of the current sprint development sequence, eliminating unnecessary questions and communication.

# Product Architecture

# Code craft

# Capability with Tools

Show evidence of the use of all tools used, including:

  - screenshots
  - set up instructions
  - configuration files
 
## Git/GitHub

### Codebase

We use Git/Github for software version control and code hosting. The link is <https://github.com/Yellow-Spotted-Lizard/SERLER>

#### Screenshot of Github repository

![Github Repo](img/capacity-tools/github-screenshot.png)

#### Setup instructions

It is simple and handy to setup a github repository. First, to create a new repository on Github by clicking the "+" menu and then "New repository" item, and then setup the name, description and a few options. Second, clone the new created repository to local disk by `git@github.com:Yellow-Spotted-Lizard/SERLER.git` and it's ready for development.

#### Configuration

##### Git config 

Git can be configured by the file `$PREFIX/etc/gitconfig` (system level, accessed by `--system` option), `$HOME/.gitconfig` (user level, accessed by `--global` option), `$REPOSITORY/.git/config` (repository or local level, default value if no option specified). The configuration at a more specific level can override previous ones.

The `git config --list --show-origin` show all configurations and source files (this screenshot only show part of configurations):

![Git configuration list](img/capacity-tools/git-config-screenshot.png)

To set an option, one can use `git config [--system|--global] <key> <value>` command to set one option, or simply open one of the configuration files with any text edit (or with `git config [--system|--global] --edit` to open such files) and do the editing, like:

![Git configuration editing](img/capacity-tools/git-config-edit.png)

##### Git ignore file

To tell git not to manage certain files into the repository, use a .gitignore file. Unlike the git config files, .gitignore file can be part of the repository (config files are not committed into the repository). Such file is a list of file path patterns with one pattern per line, and wildcard can be used. Example:

![Git ignore file](img/capacity-tools/git-ignore-file.png)

In this file we ignored several kinds of files: npm libraries (node_modules), build output (/build), local configuration files (.env.local, etc), log files (npm-debug.log*, etc), etc

### Documentation: Github Wiki

We also use Github's Wiki function as a central place to keep our documents at <https://github.com/Yellow-Spotted-Lizard/SERLER/wiki>. Screenshot:

![Github Wiki](img/capacity-tools/github-wiki-screenshot.png)

The convenience of Github wiki is that it is also a Git repository which can be cloned at <https://github.com/Yellow-Spotted-Lizard/SERLER.wiki.git>. It contains a list of wiki page files. We are using markdown format by it also support other formats like Mediawiki and Org-mode. Another way to edit Github Wiki is to edit it directly in the browser by clicking the "edit" button, like:

![Github Wiki Online Editing](img/capacity-tools/git-wiki-edit.png)

When we committed and pushed the changes, the Wiki page will be updated automatically.


## TravisCI

We use TravisCI as our Continuous Integration (CI) system. Simply speaking, when new changes are pushed to a branch or a new pull request is created, TravisCI job will be triggered automatically. The jobs typically contain automatic build and test, but can also be customized, e.g. we made automatic deployment on the develop branch after the success of testing. Here is a screenshot of recent runs:

![TravisCI recent jobs](img/capacity-tools/travis-ci-recent-runs.png)

### Setup instructions

To setup TravisCI, first grant permission to Github repository. This can be done by clicking the "Manage repositories on GitHub" button at TravisCI's setting page, and then set "Repository access" at Github's setting page. It can be configured either apply TravisCI on all repositories, or only selected ones.

![TravisCI settings](img/capacity-tools/travis-ci-setup.png)

![Github settings for TravisCI](img/capacity-tools/github-travis-ci-all.png)

To run TravisCI jobs appropriately, it is required to setup the configuration file, as described in next section.

### Configuration files

A '.travis.yml' file under the root of repository is required for TravisCI. Our .travis.yml file is here: <https://github.com/Yellow-Spotted-Lizard/SERLER/blob/master/.travis.yml>

First it is specified that this is a NodeJS project by

```yaml  
  language: node_js 
  node_js:
    - "node"
```

We also specified the NodeJS version in "package.json" file:

```json
  "engines": {
    "node": ">=10.0.0"
  },
```

Then it is declared the requirement of MongoDB:

```yaml
  services:
    - mongodb
```

Then we add a "deploy" task to do automatic deployment once the build and test are successful. The following piece of code specified that the project will be deployed to Heroku, only on "develop" branch, and the Heroku application name is "yellow-spotted-lizard-serler".

```yaml
  deploy:
    provider: heroku
    api_key: 9439cfbd-fa1f-450e-b67e-ac3fcd9c252a
    on: develop
    app:
      develop: yellow-spotted-lizard-serler
```

The next section is the configuration on notification to Slack. We use Slack as our daily communication tool so it would be convenient if we can get notified once a TravisCI has finished either successfully or not. In this part, we made TravisCI always send notification on both success and failure to a certain Slack channel (so the TravisCI notifications won't be mixed with other messages, which is more readable). Here is a snapshot of our Slack channel for TravisCI:

![Slack Channel for TravisCI](img/capacity-tools/travis-ci-slack-notification.png)

### A Typical run log of TravisCI

Here is screenshots of logs from a typical TravisCI job. First it setup environments, and then run `npm ci` command. In this phase, it first install all dependencies by `npm install` command, and then it run a `postinstall` because we add this hook in our "package.json" file to build React project into a static file for deployment environment. Then a `npm test` command will be executed to run all test cases.

![TravisCI log](img/capacity-tools/travis-ci-run-detail.png)

![TravisCI log(cont)](img/capacity-tools/travis-ci-run-detail-2.png)

After all test cases pass, it will run deployment to heroku:

![TravisCI log(cont)](img/capacity-tools/travis-ci-run-detail-3.png)

## Unit testing

We use Mocha, Chai with chai-http & chai-things to test the back-end APIs. Chai-http is a library for test web apps, and chai-things is a library for more convenient and readable assertion.

### Mocha/Chai

#### Installation

To use Mocha/Chai for testing first we need to install them in our back-end project with commands

```bash
npm install --save-dev mocha chai chai-http chai-things
```

Here we use `--save-dev` for dependencies only at development stage instead of running stage, because testing tools are not required at runtime. The result is shown in our ["package.json" file](https://github.com/Yellow-Spotted-Lizard/SERLER/blob/master/api/package.json):

```json
  {
    "devDependencies": {
      "chai": "^4.2.0",
      "chai-http": "^4.3.0",
      "mocha": "^6.2.1"
    }
  }
```

We also add a script to run test:

```json
  {
    "scripts": {
      "test": "mocha --exit"
    }
  }
```

#### Write test cases

Then add test cases to our project. All test cases are here: <https://github.com/Yellow-Spotted-Lizard/SERLER/tree/develop/api/test>. The following snapshot is a piece of code of typical test case with Mocha/Chai:

![A Test Case](img/capacity-tools/mocha-chai-code.png)

In this case, we first import required libraries, and then do several setups like tell Chai to use chai-http and chai-things. Then the test cases is started by the `it()` function of Mocha, and it's a good idea to group test cases by the `describe()` feature. With `describe()` and `it()`, we can also specify which test cases will be executed when running Mocha by

`mocha --grep <pattern>`

Then only the test suites or test cases match that `<pattern>` will run.

With chai-http, we can directly test the express app imported from our 'app.js' file and send HTTP request to it. In this case, we asserted that the HTTP response should be an array with a length of 1. 

With chai-things, we can do assertions on elements in an array of objects. For example, our API will return search results as a JSON array of objects:

```json
[
  {
    // a document
    "title": "...",
    "authors": [],
  },
  {
    //... more documents
  }
]
```

Then we can assert on the `title` property of one element by `res.body.should.be.to.include.something.that.has.property('title', '...')`.

#### Run log

### Cucumber/Selenium

## Heroku

We use heroku as the application hosting platform. The app address is <https://yellow-spotted-lizard-serler.herokuapp.com>.

### Screenshot

Screenshots of the settings and application:

![Overview of settings](img/capacity-tools/heroku-app-overview.png)

![Deployed Application](img/capacity-tools/heroku-app.png)

### Setup Instruction

We setup Heroku app in two ways: manual deployment and automatic deployment from TravisCI.

#### Manual Deployment

To setup Heroku application, first need to install Heroku CLI tool following official guild, then run `heroku login` for authentication so that the subsequent operations can be permitted.

Then create a new Heroku app, "yellow-spotted-lizard-serler" in our case, with `heroku create yellow-spotted-lizard-serler`. This command will create a remote Git repository on Heroku, as can be seen by `git remote -v`:

```
stone SERLER% git remote -v
heroku	https://git.heroku.com/yellow-spotted-lizard-serler.git (fetch)
heroku	https://git.heroku.com/yellow-spotted-lizard-serler.git (push)
origin	git@github.com:Yellow-Spotted-Lizard/SERLER.git (fetch)
origin	git@github.com:Yellow-Spotted-Lizard/SERLER.git (push)
```

Then we can deploy our code simply with `git push` command. In addition, we want to push our codes in develop branch instead of master, but the remote repository on Heroku is using master branch, so we need to push local develop branch to remote master branch by

```bash
git push heroku develop:master
```

#### Setup for automatic deployment from TravisCI



## Team Workflow Board: Asana

> with user stories and acceptance tests and regular update by all team members

## Daily Communication: Slack


# Product Quality Assurance