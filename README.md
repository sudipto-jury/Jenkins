Started by user Sudipto

Running as SYSTEM
Building in workspace /var/jenkins_home/workspace/first job
The recommended git tool is: NONE
No credentials specified
 > git rev-parse --resolve-git-dir /var/jenkins_home/workspace/first job/.git # timeout=10
Fetching changes from the remote Git repository
 > git config remote.origin.url https://github.com/sudipto-jury/Jenkins.git # timeout=10
Fetching upstream changes from https://github.com/sudipto-jury/Jenkins.git
 > git --version # timeout=10
 > git --version # 'git version 2.47.3'
 > git fetch --tags --force --progress -- https://github.com/sudipto-jury/Jenkins.git +refs/heads/*:refs/remotes/origin/* # timeout=10
 > git rev-parse refs/remotes/origin/main^{commit} # timeout=10
Checking out Revision 08521224a44086c7aa00e1dd482c595e75d5d17d (refs/remotes/origin/main)
 > git config core.sparsecheckout # timeout=10
 > git checkout -f 08521224a44086c7aa00e1dd482c595e75d5d17d # timeout=10
Commit message: "Create file.sh"
 > git rev-list --no-walk 08521224a44086c7aa00e1dd482c595e75d5d17d # timeout=10
[first job] $ /bin/sh -xe /tmp/jenkins9955057914301556067.sh
+ whoami
jenkins
+ id
uid=1000(jenkins) gid=1000(jenkins) groups=1000(jenkins)
+ pwd
/var/jenkins_home/workspace/first job
+ hostname
4bd7207da893
+ chmod +x file.sh
+ ./file.sh
Hello All, Welcome to my jenkins's workshop
Finished: SUCCESS
