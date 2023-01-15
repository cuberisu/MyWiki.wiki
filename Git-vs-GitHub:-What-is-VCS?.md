## VCS란?
A **VCS (Version Control System)** is a set of tools that track the history of a set of files.  
This means that you can tell your VCS to save the state of your files at any point.  
Saving the state is similar to creating a backup copy of your working directory.  
When using Git, we refer to this saving of state as _making a commit_.

When you make a commit in Git, you add a commit message that explains at a high level what changes you made in this commit.  
Git can show you the history of all of the commits and their commit messages.  

**VCS (Version Control System, 버전 관리 시스템)** 는 파일 집합의 기록을 추적하는 도구이다.  
VCS에 언제든지 파일 상태를 저장하도록 지시할 수 있다.  
상태를 저장하는 것은 작업 디렉터리의 백업 복사본을 만드는 것과 비슷하다.  
Git을 사용할 때 이러한 상태 저장을 _commit 만들기_ 라고 한다.

커밋할 때에는 커밋 메시지를 추가하는 것이 좋다.  
커밋 메시지는 무엇을 변경하였는지 설명하는 메시지를 뜻한다.  
Git은 모든 커밋의 기록과 커밋 메시지를 보여줄 수 있다.  


## Git  
**Git** is a free and open-source distributed version control system, a tool to manage your source code history.  
You can find Git to download at git-scm.com and they also have great resources for documentation.  

**Git**이란 오픈소스를 효율적으로 관리하기 위한 대표적인 분산형 버전 관리 시스템(VCS)이다.  
Git에서는 소스코드가 변경된 이력을 쉽게 확인할 수 있으며, 특정 시점에 저장된 버전과 비교하거나 특정 시점으로 되돌아갈 수도 있다.  
또 내가 올리려는 파일이 누군가 편집한 내용과 충돌한다면, 서버에 업로드할 때 경고 메시지가 발생된다.  
Git을 이용하려면 프로그램을 설치해야 한다.  
Git에 이력을 저장하려면 **Commit**을 하면 된다.  
Commit하면 로컬 저장소에 변경 이력이 기록되며, 이를 타인과 공유하기를 원한다면 Push 작업을 통해 원격 저장소로 올려야 한다.  

## GitHub  
**GitHub** is a cloud-based code hosting platform for version control and collaboration.  
It lets you and others work together on projects from anywhere. You can use Github through a web portal or desktop GUI or Git shell.  

**GitHub**는 버전 제어 및 협업을 위한 클라우드 기반 코드 호스팅 플랫폼이다.  
어디에서나 다른 사람과 함께 프로젝트를 작업할 수 있다.  
GitHub는 웹 포털이나 데스크톱 GUI 또는 Git 셸을 통해 사용할 수 있다.  
Git으로 관리한 로컬 저장소는 **Push**를 통해서 GitHub 원격 저장소에 올릴 수 있으며,  
**Pull**을 통해 다시 로컬 저장소로 보낼 수 있다.  

