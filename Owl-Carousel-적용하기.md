
### 1. Owl-Carousel 준비하기

owl-carousel 을 사용하게 되면 쉽게 carousel slider를 만들 수 있다.

  1. 우선 [owl-carousel](http://owlgraphic.com/owlcarousel/) 에서 1.3.2 버전을 다운로드 받는다.
  2. 다운로드 받으면 아래와 같이 폴더가 구성되어있다.

  > owl.carousel
  >   - assets
  >   - changelog.html
  >   - demos
  >   - index.html
  >   - LICENSE
  >   - owl-carousel
  >   - README.md

  3. 위 내용에서 필요한 것은 `assets` 폴더 아래에 있는 `js`, `css`, `img` 내에 있는 파일들과 `owl-carousel` 폴더 내에 있는 `.js`, `.css` 파일들이다.
  4. Rails의 Asset Pipeline로 인해 필요한 파일들을 rails 애플리케이션 내 `app/assets` 로 옮길 때에 주의가 필요하다.
  5. Rails의 `assets/images`, `assets/javascripts`, `assets/stylesheets` 디렉토리 아래에 `owl-carousel` 디렉토리를 만든다.
  6. 이미지 파일은 `assets/images/owl-carousel`로 옮기는 식으로 `.js` 파일, `.css` 파일도 옮겨준다.
  7. 준비는 끝났다.


### 2. Owl-Carousel 적용시키기

  owl-carousel 을 적용할 때에는 owl-carousel 이 필요한 view 파일에 다음 내용을 추가하면 된다.

  * 2.1 Load jQuery and include Owl Carousel plugin files *
  ```html
   <!-- stylesheet, javascripts 선택적으로 적용하기 -->
   <!-- stylesheet_link_tag -->
   <!-- javascript_include_tag -->
   
   <!-- Important Owl stylesheet -->
   <!-- <link rel="stylesheet" href="owl-carousel/owl.carousel.css"> -->
   <%= stylesheet_link_tag "owl-carousel/owl.carousel" %>

   <!-- Default Theme -->
   <!-- <link rel="stylesheet" href="owl-carousel/owl.theme.css"> -->
   <%= stylesheet_link_tag "owl-carousel/owl.theme" %>

   <!--  jQuery 1.7+  -->
   <!-- <script src="jquery-1.9.1.min.js"></script> -->
   <%= javascript_include_tag "owl-carousel/jquery-1.9.1.min" %>
 
   <!-- Include js plugin -->
   <!-- <script src="assets/owl-carousel/owl.carousel.js"></script> -->
   <%= javascript_include_tag "owl-carousel/owl.carousel" %>

  ```

  기존 css, javascript 파일을 연결하는 것과 조금 다르게 `stylesheet_link_tag`와 `javascript_include_tag` 를 이용하여 적용시킨다.

  * 2.2 Set up your HTML *
   ```html
   ...
   <div id="owl-example" class="owl-carousel">
     <div> Your Content </div>
     <div> Your Content </div>
     <div> Your Content </div>
     <div> Your Content </div>
     <div> Your Content </div>
     <div> Your Content </div>
     <div> Your Content </div>
     ...
   </div>
   ```

  carousel slider가 필요한 부분에 `id`와 `class`를 이용하여 작성한다.

  * 2.3 Call the plugin *

  ```html
  ...
  <script type="text/javascript">
    $(document).ready(function() {
 
    $("#owl-example").owlCarousel();
 
    });
  
  </script>
  ```

  기본적인 적용은 위와 같고, customize를 하기 위해선 [owl-carousel #demo](http://owlgraphic.com/owlcarousel/#demo) 나 [owl-carousel #customizing](http://owlgraphic.com/owlcarousel/#customizing)을 참고 하기 바란다.


