```
전자정부표준프레임워크(eGovFrame) 5.0 환경에서 CSS를 수정하고 Maven Update까지 진행했음에도
이전 스타일이 그대로 적용되는 현상은 주로 브라우저 캐시, 서버 배포 경로(wtpwebapps),
또는 중복된 CSS 파일 로드 때문에 발생합니다.
가장 흔한 원인 4가지와 해결 방법을 차례대로 확인해 보세요.
```
# 브라우저 캐시 문제 (가장 흔함)

```
웹 브라우저는 로딩 속도를 높이기 위해 CSS나 JS 같은 정적 자원을 로컬에 저장(캐싱)해 둡니다.
서버의 파일이 바뀌었더라도 브라우저가 기존 캐시 파일을 계속 불러오고 있을 가능성이 높습니다.
```
## 해결 방법:
1. 크롬(Chrome) 등 브라우저에서 F12를 눌러 개발자 도구를 엽니다.
2. 개발자 도구가 열린 상태에서 상단의 새로고침 아이콘을 마우스 우클릭합니다.
3. 캐시 비우기 및 강력 새로고침을 클릭합니다. (단축키: Ctrl + Shift + R 또는 Ctrl + F5)
4. 개발자 도구의 [Network] 탭에서 Disable cache에 체크해 두면 개발 중 캐시 문제를 예방할 수 있습니다.

# WAS(Tomcat)의 배포 경로(wtpwebapps) 동기화 오류

이클립스(eGovFrame Dev)에서 Maven > Update Project를 실행하더라도, 실제로 Tomcat이 바라보는 배포 디렉토리(wtpwebapps)에는 이전 파일이 덮어씌워지지 않고 남아있는 경우가 종종 있습니다.
• 해결 방법:
	1. 하단의 [Servers] 탭에서 사용 중인 Tomcat 서버를 우클릭합니다.
	2. Clean... 및 Clean Tomcat Work Directory...를 차례로 실행합니다.
	3. 프로젝트 우클릭 > Run As > Maven clean 실행 후 서버를 재시작합니다.

3. 다른 경로의 동일한 CSS 파일 로드 (중복 파일)

전자정부표준프레임워크는 공통 컴포넌트 구조상 비슷한 이름의 CSS 파일(com.css, board.css 등)이 여러 폴더(css/egovframework/com/... vs css/egovframework/com/cmm/...)에 나뉘어 있는 경우가 많습니다. 내가 수정한 파일이 아닌 다른 폴더의 CSS 파일을 JSP에서 <link> 태그로 불러오고 있는지 확인해야 합니다.
• 해결 방법:
	1. 브라우저 개발자 도구(F12)의 [Elements(요소)] 탭에서 해당 <h2> 태그를 선택합니다.
	2. 우측 [Styles] 패널에서 .wTableFrm h2 스타일 옆에 표시된 CSS 파일명과 줄 번호(예: com.css:142)를 클릭합니다.
	3. 상단 주소창이나 [Sources] 탭을 통해 브라우저가 실제로 읽어온 CSS 파일의 정확한 경로를 확인하고, 이클립스의 해당 경로 파일을 수정했는지 대조합니다.

4. 프로젝트 빌드(Build) 미반영

이클립스의 자동 빌드 설정이 꺼져 있거나 꼬여서 src/main/webapp의 변경 사항이 target 폴더로 넘어가지 않았을 수 있습니다.
• 해결 방법:
	• 상단 메뉴에서 Project > Build Automatically가 체크되어 있는지 확인하고, Project > Clean...을 선택해 전체 프로젝트를 다시 빌드합니다.
위 방법들을 시도해도 해결되지 않는다면 아래 내용을 알려주시면 더 정확한 원인을 찾아드릴 수 있습니다.
• 수정하신 CSS 파일의 전체 경로 (예: /css/egovframework/com/...)
• 개발자 도구(F12)의 Network 탭에서 해당 CSS 파일을 클릭했을 때 나오는 요청 URL(Request URL)
