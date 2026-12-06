Tailwind CSS에서는 leading-* 클래스나 폰트 크기 클래스 뒤에 /를 붙이는 방식으로 line-height(행간)를 지정해요. [1] (https://tailwindcss.com/docs/line-height), [2] (https://www.youtube.com/watch?v=3B7owaz2ECc)

1. leading-* 유틸리티 사용

• 간격 배율/숫자 기반: leading-none (line-height: 1), leading-6, leading-8처럼 숫자를 붙여 간격을 조절합니다. (숫자 기반 유틸리티는 테마의 --spacing 값을 기준으로 계산됩니다.)
• 임의 값(Arbitrary value): leading-[1.75], leading-[28px]처럼 대괄호 안에 원하는 값을 직접 넣을 수 있어요.
• 커스텀 속성: leading-(--my-leading) 형태로 CSS 변수를 활용할 수도 있습니다. [1] (https://tailwindcss.com/docs/line-height), [2] (https://jurr.tistory.com/16), [3] (https://coddy.tech/learn/ko/tailwind/fundamentals/line_height), [4] (https://www.youtube.com/watch?v=3B7owaz2ECc)

2. 폰트 크기와 함께 지정 (text-<size>/<leading>)

텍스트 크기 클래스 뒤에 슬래시(/)를 붙여 글자 크기와 행간을 한 번에 설정할 수 있어요. [1] (https://tailwindcss.com/docs/line-height), [2] (https://www.youtube.com/watch?v=3B7owaz2ECc)
• 예시: text-sm/6, text-lg/7, text-base/[1.6]
• 별도로 행간을 적지 않으면 해당 text-* 클래스의 기본 line-height가 적용됩니다. [1] (https://tailwindcss.com/docs/line-height), [2] (https://www.youtube.com/watch?v=3B7owaz2ECc)

3. 반응형 적용

md:leading-7, lg:text-xl/8처럼 브레이크포인트 접두사를 붙여 화면 크기별로 다르게 줄 수 있습니다. [1] (https://tailwindcss.com/docs/line-height)
자세한 옵션과 예시는 Tailwind CSS line-height 문서에서 확인할 수 있습니다. [1] (https://tailwindcss.com/docs/line-height)
원하는 글자 크기나 행간 값(px, 배수 등), 혹은 Tailwind 버전을 알려주시면 딱 맞는 클래스 조합을 바로 알려드릴게요.
