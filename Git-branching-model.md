### 성공적인 git 브랜치 모델 전략

일년전, 나는 회사와 개인적으로 경험했던 프로젝트를 소개하는 개발 모델에 대해 성공적으로 발표를 했었다.
하지만 이 것에 대한 중요함을 잘 모르고 있었다. 나는 브랜치나 배포 전략에 대해 말하고 싶지 않았다.

<img src="http://nvie.com/img/git-model@2x.png" width=50%/>



### Decentralized but centralized 
브랜치 모델이 잘된 저장소 세팅은 중앙집권화된 "truth" 저장소가 있다. 이 저장소가 "central one"이다. 우리는 이것을 "origin"이라고 부르고 이 이름은 git 유저에게 매우 친숙한 이름이다. 



### The main branches
이 개발 모델은 기존에 사용하는 모델의 영향을 받았다. 이 중앙 저장소는 지우지 않아야 하는 두개의 메인 브랜치를 가지고 있다. 
- master
- develop

중앙 저장소에 있는 master는 git 유저가 잘 알고 있는 브랜치이다. master와 평행하게 devlop 브랜치가 있다.
"origin/master"의 코드 "HEAD"가 항시 배포 가능한 상태가 되어야 한다.
"origin/develop"의 코드 "HEAD"는 다음 배포버전의 개발 코드를 가지고 있어야 한다.


### Supporting branches
master와 develop 브랜치 이외에 기능, 배포, 긴급수정사항을 개선하기 위해 다양한 브랜치가 존재한다.
메인 브랜치와 다르게 이 브랜치는 후에 삭제되므로 생명주기가 한정되어 있다. 
- Feature branches
- Release branches
- Hotfix branches

이 브랜치들은 메인 브랜치에서 나와 merge 되는 특정 목적을 가지고 있거나 엄격한 규칙을 가지고 있다.
We will walk through them in a minute.
1분 튜토리얼! (walk through 설명 해줄게)

By no means are these branches “special” from a technical perspective.
이 브랜치들은 기술적인면에서 봤을때 어렵지 않다. 다만 어떻게 사용할지에 따라서 그 형태를 결정한다.

Feature branches 

**May branch off from:**
- develop
**Must merge back into:**
- develop
**Branch naming convention:**
- anything except master, develop, release-*, or hotfix-*
<img src="http://nvie.com/img/fb@2x.png" width=20%/>

Feature branches 는 develop를 모태로 가지를 치고 develop로 merge를 해야한다. naming convention은 `master, develop, release-*, or hotfix-*`를 제외한 어떤것을 써도 된다.
