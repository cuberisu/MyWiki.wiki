PS C:\Source\PythonScripts\College> `git push origin main`  
To https://github.com/cuberisu/College.git  
 ! [rejected]        main -> main (fetch first)  
error: failed to push some refs to 'https://github.com/cuberisu/College.git'  
hint: Updates were rejected because the remote contains work that you do  
hint: not have locally. This is usually caused by another repository pushing  
hint: to the same ref. You may want to first integrate the remote changes  
hint: (e.g., '`git pull ...`') before pushing again.  
hint: See the 'Note about fast-forwards' in '`git push --help`' for details.  

본격적으로 push하기 전에 GitHub에 있는 내용을 local repository에 반영해야 한다.  
처음에 한번 해주어야 이후 정상적으로 local repository의 파일을 GitHub에 업로드할 수 있다.  
`git pull origin master --allow-unrelated-histories`  
