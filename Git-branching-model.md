### TO DO
- 경어체로 쓰기
- 번역본 고도화하기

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

이 브랜치는 가깝거나 먼 미래에 배포할때 필요한 기능을 개발할때 사용한다. 기능 개발을 시작할때, target release가 되는 시점은 알수 없다. 개발이 완료되기 전까지는 계속 살아 있고 develop로 merge(배포시 새로운 기능을 도입하기로 결정했을때) 되거나 discard(개발의도와 다르게 개발된경우) 된다.

Feature branches는 developer 저장소에만 존재하고 origin에는 존재하지 않는다.

**Creating feature branch(브랜치 생성)**
새로운 기능을 개발하기 시작할때 "develop"에서 분리해 가지를 친다.
```
$ git checkout -b myfeature develop
Switched to a new branch "myfeature"
```

**Incorporating a finished feature on develop(개발 마무리되면 통합하기)**

```
$ git checkout develop
Switched to branch 'develop'
$ git merge --no-ff myfeature
Updating ea1b82a..05e9557
(Summary of changes)
$ git branch -d myfeature
Deleted branch myfeature (was 05e9557).
$ git push origin develop
```

`--no-ff` 옵션은 merge를 할때 새로운 commit을 생성한다. 이것은 feature branch와 commit 내역을 보존하기 위해서이다.
![그림3](http://nvie.com/img/merge-without-ff@2x.png)

후자(latter case)의 경우 기능 개발에 관련된 변경내역을 파악하기가 불가능하다. 로그 메시지를 읽어야한다. 후자의 경우 `--no-ff`를 쓸때를 비교하여 신규 기능을 reverting 할때 매우 골치아프다. 
물론, empty commits 객체를 얻지만 이것보다 얻는 것이 더 크다.


Release branches

**May branch off from:**
develop
**Must merge back into:**
develop and master
**Branch naming convention:**
release-*


Release branches support preparation of a new production release. 
They allow for last-minute dotting of i’s and crossing t’s.
Furthermore, they allow for minor bug fixes and preparing meta-data for a release (version number, build dates, etc.).
dotting of i’s and crossing t’s(자세히 설명하다)

Release branches는 새로운 기능을 포함하여 배포 가능한 상태를 유지한다.
지난 과거를 자세히 설명해준다.
게다가, 사소한 버그나 meta-data를 배포를 가능하게 한다.
 
By doing all of this work on a release branch, the develop branch is cleared to receive features for the next big release.

이 것들은 release branch에서 진행하며, develop branch는 다음 배포를 위해 정리된다.

새로운 배포버전의 요구사항을 만족했을 경우에 develop branch에서 release branch로 가지를 치고 나간다.
이경우 develop branch에는 모든 기능들이 merge 되어 있다.
후에 배포될 기능들은 아직 merge가 안되 있을 것이다. 그 것들은 나중을 위해서 대기중이다.


곧 다가올 배포에 version number을 정하는 것은 release branch의 확실한 시작이다 - 더 이전은 안됨.
그 기간동안, develop branch는 다음 배포를 준비하고 있지만 아직 0.3이 될지 1.0이 될지 release branch가 시작되기 전까지 명확하지 않다.
version number의 정의는 프로젝트의 rules이나 version number 규칙에 따라서 결정한다.

**Creating a release branch(배포 브런치 생성)**
Release branches는 develop branch에서 생성한다. 예를들면, 1.1.5는 현재 배포버전이며 큰 배포계획을 가지고 있다고 가정해보자. develop branch는 다음 배포를 위해 준비중이며 버전은 1.2가 될것이다.(1.1.6 또는 2.0 보다)
그래서 우리는 개발을 마무리하고 release branch에게 version number을 정한다.


```
$ git checkout -b release-1.2 develop
Switched to a new branch "release-1.2"
$ ./bump-version.sh 1.2
Files modified successfully, version bumped to 1.2.
$ git commit -a -m "Bumped version number to 1.2"
[release-1.2 74d9424] Bumped version number to 1.2
1 files changed, 1 insertions(+), 1 deletions(-)
```

새로운 branch로 바꾸고난 후, versioning을 한다.

가상의 새로운 버전을 반영하기 위해 파일을 변경하는 쉘 스크립트인 bump-version.sh가 있다고 생각하자. 
그리고 새로운 버전이 생성되었다고 하자.
This new branch may exist there for a while, until the release may be rolled out definitely. 
배포가 출시될때까지 이 새로운 branch가 잠시 존재했다.

이 기간동안, 버그를 수정하는 것이 이 브랜치에서 이루어진다.(develop branch 보다는)
기능이 많을 경우는 엄격하게 금지한다. 그것들은 develop branch로 merge 되며 다음 배포까지 기다린다.


**Finishing a release branch(배포 브랜치 마무리하기)**
release branch가 배포 가능한 상태가 되면 추가로 착업해야할 것들이 있다. 첫째로, release branch를 master branch로 merge 한다.(master branch가 새로운 배포버전으로 기록된다) 그 다음, 과거내역을 쉽게 참고 할수 있게 master의 commit 객체에 태그를 달아준다. 마지막으로, 수정사항이 배포버전에 반영되도록 release branch에서 develop branch로 merge 한다. 

```
The first two steps in Git:

$ git checkout master
Switched to branch 'master'
$ git merge --no-ff release-1.2
Merge made by recursive.
(Summary of changes)
$ git tag -a 1.2
```


배포를 완료했고 참조할수 있는 태그를 달았다.

Edit: You might as well want to use the -s or -u <key> flags to sign your tag cryptographically.
수정: 태그에 암호화하기 위해 -s 또는 -u <key> 옵션을 사용할수 있다.



release branch가 변화된 것을 유지하기 위해 develop branch로 merge를 한다.
```
$ git checkout develop
Switched to branch 'develop'
$ git merge --no-ff release-1.2
Merge made by recursive.
(Summary of changes)
```


This step may well lead to a merge conflict (probably even, since we have changed the version number). If so, fix 
it and commit.

이 단계는 conflict를 유발할수 있다.(아마도 version number를 변경했기 때문에). 그렇다면 conflict를 해결하고 commit을 해라.
release branch를 삭제하면 작업이 마무리 된다. 더이상 할게 없다.
```
$ git branch -d release-1.2
Deleted branch release-1.2 (was ff452fe).
```


Hotfix branches

**May branch off from:**
- master
**Must merge back into:**
- develop and master
**Branch naming convention:**
- hotfix-*

<img src="http://nvie.com/img/hotfix-branches@2x.png" width="50%" />

새로운 배포버전을 준비하는 의미에서 Hotfix branches는 release branches와 비슷하다. 그 것은 운영 환경버전에서의 허용되지 않는 상태를 즉각적으로 대처하기 위해 시작한다. 운영 버전에서 치명적인 버그가 즉각 해결되어야할때, hotfix branch가 운영버전의 master branch에 해당하는 태그에서 가지를 친다.
