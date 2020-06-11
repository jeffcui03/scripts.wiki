Welcome to the scripts wiki!

$git clone <Repo URL>
$git checkout -b <branch name>
If the file/directory does not exist, 
$git add <new file or directory>
If the file/directory does exit
$git diff <existing file or directory>
$chmod 644 <file or directory>
$git commit -m "f...."
$git remote -v
xxx is the repo name
$git remote add my-fork https://../cuix/xxx.git  
$git remote -v 
$git remote set-url --push origin NO_PUSH
$git push my-fork
fatal: To push the current branch and set the remote as upstream, use
       git push --set-upstream my-fork <branch name>
$git push --set-upstream my-fork <branch name>

Now ready to create a merge request