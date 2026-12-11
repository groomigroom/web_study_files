Tailwind CSS에서는 text-* 유틸리티 클래스를 사용해 글자 크기를 지정합니다. [1] (https://tailwindcss.com/docs/font-size), [2] (https://www.coddykit.com/ko/courses/learn_tailwind_css/font-size-and-font-weight-10738065)

1. 기본 클래스 사용 (text-xs ~ text-9xl)

기본 루트 폰트 크기(16px = 1rem) 기준으로 스케일이 정해져 있습니다. [1] (https://www.youtube.com/watch?v=A07cNqlGJ0Q), [2] (https://tailwindcss.com/docs/font-size)
• text-xs: 0.75rem (12px)
• text-sm: 0.875rem (14px)
• text-base: 1rem (16px)
• text-lg: 1.125rem (18px)
• text-xl: 1.25rem (20px)
• text-2xl: 1.5rem (24px)
• text-4xl: 2.25rem (36px)
• text-9xl: 8rem (128px) [1] (https://goodbegunishalfdone.tistory.com/entry/Tailwind-CSS-%ED%83%80%EC%9D%B4%ED%8F%AC%EA%B7%B8%EB%9E%98%ED%94%BC), [2] (https://www.coddykit.com/ko/courses/learn_tailwind_css/font-size-and-font-weight-10738065), [3] (https://tailwindcss.com/docs/font-size), [4] (https://www.youtube.com/watch?v=A07cNqlGJ0Q)
html
<p class="text-lg">조금 큰 본문 텍스트</p>
코드를 사용할 때는 주의가 필요합니다.

2. 줄 간격(line-height) 함께 지정

슬래시(/) 뒤에 줄 간격 값을 함께 적을 수 있습니다. [1] (https://tailwindcss.com/docs/font-size)
html
<p class="text-sm/6">글자 크기 14px에 줄 간격 조합</p>
<p class="text-lg/7">글자 크기 18px에 줄 간격 조합</p>
코드를 사용할 때는 주의가 필요합니다.

3. 임의의 값(Arbitrary Value) 직접 지정

정해진 스케일 외의 값이 필요할 때 대괄호([])를 사용합니다. [1] (https://tailwindcss.com/docs/font-size), [2] (https://www.youtube.com/watch?v=_xoyOfIzyJc)
html
<p class="text-[22px]">22px 직접 지정</p>
<p class="text-[1.35rem]">1.35rem 직접 지정</p>
코드를 사용할 때는 주의가 필요합니다.

4. 반응형 적용

sm:, md:, lg: 같은 브레이크포인트 접두사를 붙이면 화면 크기별로 글자 크기를 바꿀 수 있습니다. [1] (https://tailwindcss.com/docs/font-size), [2] (https://www.youtube.com/watch?v=_xoyOfIzyJc)
html
<p class="text-sm md:text-lg lg:text-2xl">화면 너비에 따라 커지는 텍스트</p>
코드를 사용할 때는 주의가 필요합니다.

5. 커스텀 크기 정의

• Tailwind v4 이상: CSS의 @theme 블록에서 --text-* 변수로 정의합니다.css
@theme {
  --text-tiny: 0.625rem;
  --text-tiny--line-height: 1rem;
}
코드를 사용할 때는 주의가 필요합니다.
• Tailwind v3 이하: tailwind.config.js의 theme.extend.fontSize에서 설정합니다. [1] (https://tailwindcss.com/docs/font-size), [2] (https://rudaks.tistory.com/entry/Tailwind-CSS-%EB%B2%88%EC%97%AD-Font-Size), [3] (https://goddino.tistory.com/entry/css-tailwind-fontsize-color-%EC%BB%A4%EC%8A%A4%ED%85%80-%ED%95%98%EB%8A%94-%EB%B2%95-1)
자세한 옵션은 Tailwind CSS 공식 문서에서 확인할 수 있습니다. [1] (https://tailwindcss.com/docs/font-size)
사용 중인 Tailwind 버전(v3 또는 v4)이나 원하는 글자 크기 단위(px, rem 등)를 알려주시면, 프로젝트 설정에 맞춘 커스텀 예시를 만들어 드릴게요.
