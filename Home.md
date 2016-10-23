# How to get access to rfateam2/rfa repository.
- Create a account on https://github.com
- Public your github's nick_name in https://russianautomation.slack.com/archives/team2_olgapca
- I will add you as Collaborator in rfateam2/rfa repository
- You will get an invitation on your email, accept the invitation
- On your Ubuntu with LiClipce
  - go to ~/workspace or other dir there your projects are placed
  - run code below


git clone https://github.com/rfateam2/rfa.git #clone repository
cd rfa
git status #get status

On branch master
Your branch is up-to-date with 'origin/master'.
nothing to commit, working directory clean

git branch -r #list all remote branches

origin/HEAD -> origin/master
origin/master
origin/korvinca

git checkout -b your_slack_nickname #create new local branch based on master. Switched to a new branch your_slack_nickname

Make changes in code, add your 

`git push origin your_slack_nickname #save your new branch to github`
