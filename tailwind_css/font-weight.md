```
Tailwind CSS에서는 font- 접두사가 붙은 유틸리티 클래스로 글자 굵기(font-weight)를 조절해요.
자세한 공식 가이드는 Tailwind CSS font-weight 문서에서 확인할 수 있어요.
```

# 기본 굵기 클래스 (100~900)

* font-thin: 100
* font-extralight: 200
* font-light: 300
* font-normal: 400 (기본값)
* font-medium: 500
* font-semibold: 600
* font-bold: 700
* font-extrabold: 800
* font-black: 900
```html
<p class="font-normal">기본 굵기(400)</p>
<p class="font-semibold">살짝 굵게(600)</p>
<p class="font-bold">굵게(700)</p>
```

# 임의 값 및 CSS 변수

```
목록에 없는 숫자나 변수를 직접 넣을 때도 font-를 써요.
```
* 임의 숫자: font-[550], font-[1000]처럼 대괄호 안에 값을 적어요.
* CSS 변수(Tailwind v4): font-(<custom-property>) 또는 font-(weight:<custom-property>) 형태로 쓸 수 있어요.

```
반응형 및 상태 적용

md:, hover: 같은 변형(variant)을 앞에 붙여서 조건부로 적용할 수 있어요. 
```
```html
<button class="font-medium hover:font-bold md:font-semibold">
  버튼 텍스트
</button>
```
