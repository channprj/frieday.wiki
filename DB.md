# 개발 중 DB 관리
개발서버에서 작업완료하고 github에 push 한 후 메인서버에서 pull 받으면 아주 매우 높은 확률로 에러가 발생.
`rake db:migrate`만으로 해결되지 않음. `up` 되어있는 기존의 db 관련 파일들을 `down`한 후 다시 올려야 하는 것 같다. 
<br />
<br />

### 참고하면 좋을 명령어
`rake db:rollback`

`rake db:migrate:redo`

`rake db:migrate:down VERSION={내리는-이전-DB-버전번호}`

`rake db:migrate:up VERSION={새로-올릴-DB-버전번호}`
<br />
<br />

DB 작업이 들어간 개발을 완료하고 나면 schema 설정도 따로 익스포트해서 옮겨야 할 것 같다.
<br />
현재 검증된 방법으로는 문제 발생 시 generate를 다시 하고, 수정했던 사항을 덮어씌우지 않으면 됨.
<br /><br />
개발 서버에서 `rake db:seed` 로 db폴더 내에 seeds.rb를 생성하고 이것을 메인서버로 옮겨서 `rake db:reset`을 진행하면 될 것 같다. db:reset은 db:seed를 동시에 진행한다고 함.
<br />
<br />
`db:setup`은 db:create --> db:schema:load --> db:seed 을 수행하고,<br />
`db:reset`은 db:drop --> db:setup 을 수행함.
