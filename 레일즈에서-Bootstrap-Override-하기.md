부트스트랩을 사용하면서 자꾸 css 우선순위가 꼬였다. 무식하게 !important 를 사용한다고 무조건 반영되지도 않는다.
부트스트랩의 코어를 직접 수정해서 사용하는 방법이 깔끔하겠지만, 별로 현명한 방법은 아니라고 생각하기 때문에, 어떻게든 오버라이드를 하기 위해 노력했다.
해결책을 찾아보니 여러가지 방법이 있다.

## 1. id값이나 추가 class를 새로 부여하여 다른 스타일을 적용
```css
#bootstrap-overrides h1 { /* 100+1=101 priority score, yay! */
  line-height: 1;
  color: inherit;
}
```

## 2. 하단에 커스텀 스타일시트를 적용
```css
@import 'bootstrap-custom';

.navbar-default .navbar-toggle {
    background-color: none;
}
...
```

## 3. 하단에 custom 스타일시트를 링크. 레일즈에서는 두번째 방법을 사용하자.
```css
<head>
...
<link rel="stylesheet" type="text/css" href="css/bootstrap.min.css">
<link rel="stylesheet" type="text/css" href="css/custom.css">
...
</head>
```

```css
...
@import 'bootstrap-custom';
@import 'bootstrap-overrides';
...
```
<br />
<br />
개인적으로는 2번이나 3번이 더 나은 방법이라고 생각한다.
하지만 레일즈에서는 파이프라인을 사용하기 때문에 그 안에서 우선순위가 다시 뒤죽박죽이 되는 것 같다.
아래의 방법도 전혀 먹히지 않았으나 해결하였다. <b>css 우선순위의 이해가 조금 부족해서 겪은 어려움이었다. none 속성은 override 되지 않는다. none 대신 transparent를 사용하니 바로 적용되었다.</b>