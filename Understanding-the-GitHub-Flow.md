# Understanding the GitHub Flow

- 5 minute read  
- [Download PDF version](https://guides.github.com/pdfs/githubflow-online.pdf)

GitHub Flow는 가볍고 branch를 기반으로 정기적으로 배포를 해야하는 팀과 프로젝트 위주의 workflow다. 이 글은 GitHub Flow를 어떻게 사용하고 왜 사용해야하는지에 대해 설명한다.


### Create a branch

When you're working on a project, you're going to have a bunch of different features or ideas in progress at any given time – some of which are ready to go, and others which are not. Branching exists to help you manage this workflow.  

프로젝트를 작업할때, 다른 기능이나 아이디어의 브랜치를 가지고 있을것이다. branching은 이런 작업흐름을 도와주기 위해 필요하다.

프로젝트에서 브랜치를 생성할때, 새로운 생각을 반영할 새로운 환경을 생성한다. 브랜치에서 변경한 것들은 master branch에 영햐을 미치지 않고, 실험을 하거나 commit을 변경하더라도 동료들에 의해 리뷰가 되지 않으면 안전하다.


- Tip
Brancing은 git의 핵심기능이고 GitHub Flow에서는 이것을 기반으로한다. master branch는 항상 배포 가능해야한다는 원칙이 존재한다.

이 것때문에 feature나 fix branch에서 작업할때, 새로운 브랜치가 master branch로부터 생성하는 것이 매우 중요하다.
무슨일을 하는지 인지할수 잇도록, 새로운 branch 이름은 반드시 서술적으로 사용해야한다.(refactor-authentication, user-content-cache-key, make-retina-avatars)


### Add commits

브랜치가 생성되면 수정응ㄹ 시작해도 된다. 파일을 추가, 수정, 삭제하더라도 브랜치에 commit을 하여 그 것을 추가를 할수 있다.
commit을 추가하는 것은 feature branch를 작업하면서 흐름을 따라가게 해준다.

commit은 다른 사람들과 내가 무엇을 했고 왜 했는지 이해할수 있도록 작업한 과거 내역을 생성한다.
각각의 commit은 commit 메시지가 담겨져 있고 왜 변경이 되었는지 설명해준다. 게다가 각각의 commit이 변화의 한부분이라도 생각하면 된다.
이 것은 bug가 발견되거나 다른 방향으로 가야한다고 생각했을때 이전 상태로 되돌리게 해준다.

- Tip
commit 메시지는 매우 중요하다. 특히 git은 변경사항을 추적하고 서버로 push를 한 것으로 기록되기 때문이다.
깔끔한 commit 메시지를 사용함으로써, 다른 사람들이 피드백을 주거나 following을 쉽게 해준다.



