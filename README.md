This is a practice README for Git commands. 

- I first created the repository and tried to clone it using Visual Studio Code using the `git clone https://github.com/Lew228/GitPractice`
- that did not work because the repository was empty so I went into the folder I wanted to use and created this readme, then tried to `git push` but I was logged into the wrong account
- to switch accounts I used the command `gh auth login --hostname github.com --git-protocol https --web` this allowed me to Authenticate Git with my Github credentials
- Github will send you a one time code then you press enter and it will open `https://github.com/login/device` in your browser
- this will allow you to sign in using a one-time password

- After getting everything initialized I used `git add .` to add all files into the commit and then `git commit` to stage the changes. 
