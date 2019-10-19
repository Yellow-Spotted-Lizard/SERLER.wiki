# Iteratively Understanding what to build (Requirements Management)

# Forecasting commitment deliverables and checking on progress (Planning and Monitoring)

# Thinking about what could go wrong and trying to avoid it happening or limit the impact if it does (Risk management)

# Working Collaboratively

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

## Unit testing

### Mocha/Chai

### Cucumber/Selenium
 
## Heroku
     
## Team Workflow Board: Asana

> with user stories and acceptance tests and regular update by all team members

## Daily Communication: Slack


# Product Quality Assurance