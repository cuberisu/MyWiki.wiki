'Black Lives Matter' 운동에 발맞춰 GitHub는 주종 관계를 뜻하는 'master', 'slave'를 다른 단어로 대체하였다.  

The **default branch** name for new repositories created on GitHub is now `main`.  

### Why main?
Many communities, both on GitHub and in the wider Git community, are considering **renaming the default branch name** of their repository from `master`. GitHub is gradually renaming the default branch of our own repositories from `master` to `main`.  

`main` is the most popular **replacement for `master`** that we're seeing across GitHub. We like it because it's short, it keeps your muscle memory intact, and it translates well across most languages.  
We're using `main` for our newly-created repositories and for the repositories we're moving now, like dependabot-core. 

초기화하지 않고 repository를 생성할 때의 command line 안내 메시지도 `main`으로 초기화하도록 변경되었다. 이전에는 Git이 알아서 기본으로 `master`를 기본으로 사용하였지만 `main`은 그렇지 않기 때문에 명시적으로 `git branch -M main`으로 branch를 생성하는 command가 추가되었다.