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