Tailwind CSS에서는 font- 접두사가 붙은 유틸리티 클래스로 글자 굵기(font-weight)를 조절해요. 자세한 공식 가이드는 Tailwind CSS font-weight 문서에서 확인할 수 있어요. [1] (https://tailwindcss.com/docs/font-weight), [2] (https://coddy.tech/learn/ko/tailwind/fundamentals/font_weight)

기본 굵기 클래스 (100~900)

• font-thin: 100
• font-extralight: 200
• font-light: 300
• font-normal: 400 (기본값)
• font-medium: 500
• font-semibold: 600
• font-bold: 700
• font-extrabold: 800
• font-black: 900 [1] (https://csstotailwind.com/ko/guides/css-typography-to-tailwind/), [2] (https://coddy.tech/learn/ko/tailwind/fundamentals/font_weight), [3] (https://tailwindcss.com/docs/font-weight)
html
<p class="font-normal">기본 굵기(400)</p>
<p class="font-semibold">살짝 굵게(600)</p>
<p class="font-bold">굵게(700)</p>
코드를 사용할 때는 주의가 필요합니다.

임의 값 및 CSS 변수

목록에 없는 숫자나 변수를 직접 넣을 때도 font-를 써요. [1] (https://tailwindcss.com/docs/font-weight)
• 임의 숫자: font-[550], font-[1000]처럼 대괄호 안에 값을 적어요.
• CSS 변수(Tailwind v4): font-(<custom-property>) 또는 font-(weight:<custom-property>) 형태로 쓸 수 있어요. [1] (https://subin2022.tistory.com/entry/%EB%9D%BC%EC%9D%B4%EB%B8%8C%EB%9F%AC%EB%A6%ACCSS-TailwindCSS-%EC%82%AC%EC%9A%A9%EB%B2%95-%EC%A0%95%EB%A6%AC%EA%B8%B0%EB%B3%B8-%EA%B8%B0%EB%8A%A5), [2] (https://tailwindcss.com/docs/font-weight)

반응형 및 상태 적용

md:, hover: 같은 변형(variant)을 앞에 붙여서 조건부로 적용할 수 있어요. [1] (https://tailwindcss.com/docs/font-weight), [2] (https://rudaks.tistory.com/entry/Tailwind-CSS-%EB%B2%88%EC%97%AD-Font-Weight)
html
<button class="font-medium hover:font-bold md:font-semibold">
  버튼 텍스트
</button>
코드를 사용할 때는 주의가 필요합니다.
원하는 Tailwind CSS 버전(v3 또는 v4)이나 커스텀 굵기 추가 방법이 궁금하다면 알려주세요.
