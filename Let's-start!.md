# How to get access to rfateam2/rfa repository
- Create a account on https://github.com
- Public your github's nick_name in https://russianautomation.slack.com/archives/team2_olgapca
- I will add you as Collaborator in rfateam2/rfa repository
- You will get an invitation on your email, accept the invitation
- On your Ubuntu with LiClipce
  - go to ~/workspace or other dir there your projects are placed
  - run code below
  - install git `sudo apt-get install git`

`git clone https://github.com/rfateam2/rfa.git` #clone repository

`cd rfa`

`git status` #get status

On branch master
Your branch is up-to-date with 'origin/master'.
nothing to commit, working directory clean

`git branch -r` #list of all remote branches

  origin/HEAD -> origin/master

  origin/korvinca

  origin/master

`git checkout -b your_slack_nickname` #create new local branch based on master. Switched to a new branch your_slack_nickname

# Make changes in your code. 
You can add this dir in LiClipce and past yor changes in files, delete or create new dir/files.

The best practice is running Python style guide checker like a pylint - https://www.pylint.org  or pep8 - https://pypi.python.org/pypi/pep8 before do commit in repository
- install pylint
- `pylint <file>`

# Push in rfateam2/rfa repository
Make sure you did the changes in your branch. 
`git status`

`git log`

`git add -all` # or - `git add <file>`

`git commit -m “message in commit”` 

`git push origin your_slack_nickname`

`git push origin your_slack_nickname` #save your new branch to github