
### git repository 관리 기준

기본적인 git의 개념, 명령어와 관련된 내용은 [pro git 2  한글번역본](https://git-scm.com/book/ko/v2) 을 참조한다.
_frieday_ 에서 사용하는 git repository 에서는 _git flow_를 최대한 지키려고 노력하고 있다.
`master`, `develop`을 기본 골격으로 하되, 기능별로 구분하는 경우 `feature`, 기존내용을 수정하는 경우 `hotfix` 로 묶어 관리한다.


### git 명령어

* 현재 사용하고 있는 _branch_의 커밋 상태확인
  - `$ git status`

* 수정된 코드내용에 대하여 _stage_(commit준비) 상태로 변경.
  - `~frieday$ git add .` : frieday 디렉토리 상태에서 진행한다. 다른 폴더의 경우 _add_ 뒤에 경로를 다르게 설정해야한다.

* 모든 변경 사항이 _stage_ 상태로 변경되면 _commit_ 준비가 되었다.
  - `$ git commit -m "(커밋메시지)"
  - 참조 : [_commit_ 히스토리 단장하기](https://git-scm.com/book/ko/v1/Git-%EB%8F%84%EA%B5%AC-%ED%9E%88%EC%8A%A4%ED%86%A0%EB%A6%AC-%EB%8B%A8%EC%9E%A5%ED%95%98%EA%B8%B0)
  - 위 참조에 나와있는 내용처럼 첫째줄은 커밋 내용 전체에 대한 간략한 요약을 적고, 한 줄을 띄고 추가 설명을 작성한다.

* 최근 커밋 수정
  - `$ git commit --amend`

* _branch_ 변경/이동
  - `$ git checkout (이동할 브랜치명)` : 기존에 있던 다른 브랜치로 이동
  - `$ git checkout -b (브랜치명)` : `-b` 옵션을 주면 checkout 하면서 브랜치를 생성하고 그 브랜치로 이동한다.

* 커밋 취소
  - `$ git reset HEAD^` : 최종 커밋을 취소. (수정된 파일 내용은 그대로 살아있다. -> 커밋은 했으나, push하지 않은 경우에 유용하다. 제대로 수정한 후에 커밋을 진행하면 된다.)
  - `$ git reset HEAD~2` : 마지막 2개의 커밋을 취소. (수정된 파일 내용은 그대로 남아있다.)
  - `$ git revert HEAD` : HEAD에서 변경한 내역을 취소하는 새로운 커밋 발행 (undo commit -> 커밋을 이미 push해버린 경우 유용)
  - `$ git reset --hard HEAD` : 수정하고 있던 내용을 마지막 커밋 상태로 되돌림. 마지막 커밋 이후 수정한 내용은 모두 없어진다. (변경을 커밋하지 않았다면 유용하다)
  - `$ git checkout -f` : 변경된 파일들을 HEAD로 모두 되돌린다. (아직 커밋하지 않은 워킹트리와 index의 수정사항 모두 사라진다. 신규추가 파일은 제외)
  - reset 옵션
    - `--soft` : working directory 보존, staging area 보존 (모두 보존)
    - `--mixed` : working directory 보존, staging area 삭제 (기본 옵션)
    - `--hard` : working directory 삭제, staging area 삭제 (모두 삭제)
  - untracked 파일 제거
    - `$ git clean -f` : 파일 제거
    - `$ git clean -f -d` : 파일, 디렉토리 제거
  - 참조블로그 : [git 작업취소](http://ecogeo.tistory.com/276)
