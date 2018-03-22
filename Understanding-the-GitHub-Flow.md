- 5 minute read
- [Download PDF version](https://guides.github.com/pdfs/githubflow-online.pdf)
- [original link](https://guides.github.com/introduction/flow/)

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


### Open a Pull Request
Pull Requests는 commit에 대해 처음 확인을 받는 것이다. Pull Request가 받아들여진다면, commit들은 Git repository와 통합이 되어야 하기때문에 누구든지 무엇이 변경되어 merge가 되는지 명확히 인지할수 있어야한다.

개발 프로세스상에서 언제든지  pull request를 오픈할수 있다: 사소하거나 어떠한 것들을 공유할때, 도움이나 충고가 필요할때, 비류가 필요할때.
Pull Request 메시지에 GitHub의 @mention 시스템을 사용하면 @mention을 당한 개발자나 팀은 피드백을 주어야한다.

- Tip  

Pull Request는 수정사항을 관리하거나 저장소를 공유할때 오픈소스 프로젝트에서 매우 유용하다. 만약 Fork나 Pull Model을 사용한다면, Pull Request는 변화에 있어 고려해야하는 점을 프로젝트 개발자에게 알림을 준다.
만약 공유된 저장소 모델을 사용한다면, Pull Request는 master branch로 merge되기 전에 코드리뷰를 하게 도와주거나 제안된 수정사항에 대한 대화를 할수 있게 도와준다.



### Discuss and review your code
Pull Request가 생성되면, 개발자나 팀이 궁금한점이나 comment가 있는 수정사항에 대해 리뷰를 한다. code style이 맞지 않는다거나 uinit test가 빠졌다거나 고쳐야할 사항이 없는 상태일 것이다. Pull Request는 이러한 형태의 대화를 장려하도록 설계했다.

commit에 대한 가벼운 대화나 피드백을 통해 push를 할수 있ㅅ다. 만약 누군가가 내가 깜빡하고 빠드린 부분에 대해 언급하거나 코드에 버그가 있을때 그것을 수정하고 push 할수 있다. GitHub는 새로운 commit과 피드백을 잘 보여준다.

- Tip  
Pull Request comment는 마크다운으로 쓰여질수 있으며 이미지나 이모지 포맷팅 등을 할수 있다.


### Deploy
With GitHub, you can deploy from a branch for final testing in production before merging to master.
GitHub는 master로 merge를 하기전 운영환경에서의 최종테스트로부터 배포가 가능하다.

Once your pull request has been reviewed and the branch passes your tests, you can deploy your changes to verify them in production. If your branch causes issues, you can roll it back by deploying the existing master into production.
Pull Request에 리뷰가 쓰여지고 test를 통과하면 운영환경에서 수정사항을 배포할수 있다.
만약 이슈가 발생하면 기존의 master branch를 이용해 롤백을 할수 있다.

### Merge
수정사항이 검증이되면, master branch에 merge를 할 차례이다.
merge가 되면 Pull Request는 과거내역을 코드에 기록한다. 그것들은 검색이 가능하므로 그 당시 결정했던 내용들을 누구에게나 알수 있게 해준다.

- Tip  
By incorporating certain keywords into the text of your Pull Request, you can associate issues with code. When your Pull Request is merged, the related issues are also closed. For example, entering the phrase Closes #32 would close issue number 32 in the repository. For more information, check out our help article.

특정 keyword를 Pull Request에 포함시킴으로써 코드 안에 이슈를 연관지을수 있다. Pull Request가 merge 될때, 관련된 issue는 자동으로 closed된다. 예를 들면 Closes #32는 해당 저장소의 32번 issue이다.
더 많은 정보는 다음 [내용](https://help.github.com/articles/closing-issues-via-commit-messages)을 참고해라.

