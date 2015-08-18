### Turbolink로 인한 문제와 해결책
Rails 4.0부터는 Turbolink 때문에 자바스크립트를 로드하지 않아 발생하는 문제가 더러 있다.<br />
성능 향상 및 웹 애플리케이션 개발에 용이하지만 UI에 jQuery를 사용할 때, 간혹 로드되지 않아 곤란한 상황이 있다.<br />
해결 방법은 아래와 같다.<br />
<br />

다음과 같이 `<body>` 태그 안에 `data-no-turbolink="true”`를 추가해주면 된다.<br />
<br />
```html
<script type="text/javascript" src="http://119.205.252.23:3000/test/jquery.mmenu.min.js"></script>
</head>
<!-- body를 다음과 같이 수정해주자. -->
<body data-no-turbolink="true">
<div id="page">
<div class="header">
```
<br />
<br />

Turbolink가 나쁜 건 아니다. 잘 활용하면 정말 좋지만, 개발하는 데 어려움을 겪는다면 끄는 것도 방법이라고 생각한다. Turbolink의 장점에 대한 설명은 하단의 내용을 참고하자.
<br />
아래는 Turbolink에 대한 설명(원문)이다.<br />
<br />

> Speed-up the client-side with Turbolinks, which essentially turns your app into a single-page javascript  application in terms of speed, but with none of the developmental drawbacks (except, maybe,  compatibility issues with some existing JavaScript packages).

<br />
<br />

위의 원문에서 서술한 바와 같이 터보링크를 사용함으로써 얻는 가장 큰 잇점은 매번 링크를 클릭할 때 마다 페이지 속 여러 Asset들을 다시 다운로드하여 리로딩하지 않아 애플리케이션의 속도를 향상시킬 수 있다.<br />
<br />
또한 이렇게 매번 자바스크립트 파일을 새로 로드하지 않아도 되기 때문에 싱글페이지앱 구현이 가능해진다. 물론 Backbone.js 나 Ember.js, Angular.js 같은 자바스크립트 프레임워크를 사용하여 웹앱을 구성하는 것과는 방식이 다르지만, 전체 페이지가 한번만 로드된다는 점과 그에 따라 브라우저 속에서 상태(state)가 보존될 수 있다는 점 등의 싱글페이지 앱(SPA)이 가능하다는 공통점이 있다.
