Tailwind CSS에서는 text-* 유틸리티 클래스를 사용해 글자 크기를 지정합니다.

# 기본 클래스 사용 (text-xs ~ text-9xl)

기본 루트 폰트 크기(16px = 1rem) 기준으로 스케일이 정해져 있습니다.
* text-xs: 0.75rem (12px)
* text-sm: 0.875rem (14px)
* text-base: 1rem (16px)
* text-lg: 1.125rem (18px)
* text-xl: 1.25rem (20px)
* text-2xl: 1.5rem (24px)
* text-4xl: 2.25rem (36px)
* text-9xl: 8rem (128px)

```html
<p class="text-lg">조금 큰 본문 텍스트</p>
```

# 줄 간격(line-height) 함께 지정

슬래시(/) 뒤에 줄 간격 값을 함께 적을 수 있습니다.
```html
<p class="text-sm/6">글자 크기 14px에 줄 간격 조합</p>
<p class="text-lg/7">글자 크기 18px에 줄 간격 조합</p>
```

# 임의의 값(Arbitrary Value) 직접 지정

정해진 스케일 외의 값이 필요할 때 대괄호([])를 사용합니다.
```html
<p class="text-[22px]">22px 직접 지정</p>
<p class="text-[1.35rem]">1.35rem 직접 지정</p>
```

# 반응형 적용

sm:, md:, lg: 같은 브레이크포인트 접두사를 붙이면 화면 크기별로 글자 크기를 바꿀 수 있습니다.
```html
<p class="text-sm md:text-lg lg:text-2xl">화면 너비에 따라 커지는 텍스트</p>
```

# 커스텀 크기 정의

* Tailwind v4 이상: CSS의 @theme 블록에서 --text-* 변수로 정의합니다.
```css
@theme {
  --text-tiny: 0.625rem;
  --text-tiny--line-height: 1rem;
}
```

* Tailwind v3 이하: tailwind.config.js의 theme.extend.fontSize에서 설정합니다.
