### GitHub(remote repository)로 업로드하기

    원격 저장소 주소 등록 : git remote add 원격저장소이름 깃허브저장소주소
    원격 저장소에 로컬 저장소 업로드(push) : git push 원격저장소이름 master(branch)

'git remote add origin' 명령어 다음에 복사한 URL를 붙여줍니다.  
Bash에서 붙여넣기는 [Shift + Insert] 입니다.  
origin은 원격 저장지 주소를 대표하는 이름이기 때문에 뭘로 지정해도 상관없습니다.  
하지만 깃허브에서 내려받을 경우 해당 로컬 저장소가 가지고 있는 URL 주소의 기본 이름이 "origin"이기 때문에 통일해서 사용하는게 좀 더 수월합니다.  

본격적으로 push하기 전에 GitHub에 있는 내용을 local repository에 반영합니다.  
이렇게 처음에 한번 해주어야 이후 정상적으로 local repository의 파일을 GitHub에 업로드할 수 있습니다.   
`git pull origin master --allow-unrelated-histories`

등록된 원격 저장소들을 확인하는 명령어: `git remote -v`