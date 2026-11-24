<h1>No setup, Just talk</h1>
<h3 data-ke-size="size23">아내 전용 봇 "무냥"과 하루 리허설</h3>
<p data-ke-size="size16">아내와 함께 뜨개 도안을 만드는 웹앱을 만들고 있다. 아내가 1차 사용자이자 QA다.</p>
<p data-ke-size="size16">아내의 요구사항은 단순했다.</p>
<p data-ke-size="size16"><code>내가 직접 시킬 수 있게 해줘</code></p>
<p data-ke-size="size16">&nbsp;</p>
<p data-ke-size="size16">마침 Hermes Agent가 떠있었고, 슬랙으로 지시할 수 있다.<br />근데 아내는 개발자가 아니다.</p>
<p data-ke-size="size16">&nbsp;</p>
<p data-ke-size="size16">바로 착수해서, 아내가 할 수 있게 해줬다.<br />아내는 슬랙 DM 두 번으로 입력칸 예시 문구를 바꾸고, 스테이징에서 확인하고, 운영 반영까지 요청했다. 요청부터 운영 머지까지 내가 한 일은 머지 버튼 한 번 이었다. 그 사이에 무엇을 열어 줄지 다시 정했고, 경계를 코드로 넣었고, 리허설에서 "매번 내가 끼어들어야 하는 지점" 세 개를 메웠다.</p>
<h2 data-ke-size="size26">TL;DR</h2>
<p data-ke-size="size16"><b>비개발자에게 에이전트를 열어 줄 때 경계는 프롬프트가 아니라 코드에 두어야 했다. 그리고 리허설의 진짜 목적은 "막히는 곳"이 아니라 "매번 내가 해줘야만 하는 곳"을 찾는 일이었다.</b></p>
<ul style="list-style-type: disc;" data-ke-list-type="disc">
<li><b>"슬랙에 초대하면 된다"를 의심했다.</b> 그대로 하면 아내가 내 다른 레포 전부, 내 장기 메모리까지 나와 같은 권한으로 쓴다. Hermes는 한 인스턴스 안에서 사용자별 권한을 나누지 못한다. &rarr; 아내 전용 Slack 앱 + 아내 전용 Hermes 프로필로 분리했다.</li>
<li><b>아내가 보기 편한 스테이징을 세팅했다</b> <code>dev</code> 브랜치 + 운영과 같은 설정으로. 모든 작업이 <code>dev</code>를 거치고, 운영은 <code>dev &rarr; main</code> 릴리스 PR로만 나간다.</li>
<li><b>래퍼가 곧 경계다.</b> 아내용 진입점이 ① 바뀐 파일을 허용 목록과 대조하고 ② 전체 테스트를 직접 돌리고 ③ push&middot;PR까지 직접 한다. 아내 쪽 봇에는 <code>git</code>&middot;<code>gh</code>가 없다.</li>
</ul>
<h2 data-ke-size="size26">1. 해결책 형태로 온 요구사항</h2>
<p data-ke-size="size16">처음 떠올린 구성은 이랬다. <code>dev</code> 브랜치를 만들고 운영과 똑같은 설정으로 Vercel 프로젝트를 하나 더 띄운다.</p>
<p data-ke-size="size16">아내가 슬랙에서 봇을 부르면 <code>dev</code>에 PR이 올라오고, 내가 머지하면 스테이징에 배포되고, 아내가 확인하고 운영 PR까지 슬랙에서 연다.</p>
<p data-ke-size="size16">&nbsp;</p>
<p data-ke-size="size16">구성 자체는 나쁘지 않았지만 <b>해결책 형태로 온 요구사항은 전제부터 다시 본다</b>는 게 내 규칙이다.</p>
<p data-ke-size="size16">스테이징보다 먼저 정할 게 있었다. 지금 봇은 "말을 거는 사람 = 나"를 전제로 만들어져 있다. 아내를 허용 사용자에 그냥 추가하면,</p>
<ul style="list-style-type: disc;" data-ke-list-type="disc">
<li>내가 관리하는 레포 열세 개 전부에 작업을 맡길 수 있고,</li>
<li>내 장기 메모리(회사 일 기록 포함)를 조회할 수 있고,</li>
<li>봇의 기억 파일(내 규칙&middot;맥락)이 아내 대화에도 그대로 들어가고, 다른 사람의 대화 기록도 검색할 수 있다.</li>
</ul>
<p data-ke-size="size16">그래서 첫 질문은 "어디까지 열어 줄까"였고, 답은 <b>앱 하나만</b>이었다.</p>
<h2 data-ke-size="size26">2. 사용자별 권한이 없으면 인스턴스를 나눈다</h2>
<p data-ke-size="size16">Hermes 소스와 문서를 읽어 확인한 사실은 세 가지다.</p>
<ul style="list-style-type: disc;" data-ke-list-type="disc">
<li>공식 보안 문서가 명시한다. 허용된 사용자는 모두 똑같이 신뢰하고, 호출자별 권한은 모델링하지 않는다. 다르게 하려면 인스턴스를 나눠라.</li>
<li>권한을 나누는 단위는 <b>프로필</b>이다. 프로필마다 설정&middot;비밀 값&middot;기억&middot;MCP&middot;승인 규칙&middot;대화 기록이 따로다. 프로필이 둘 이상이면 게이트웨이 하나가 여러 프로필의 봇을 같이 돌린다.</li>
<li>다만 <b>같은 OS 사용자 아래 프로필은 보안 경계가 아니다.</b> 터미널이 있으면 다른 프로필의 파일도 읽을 수 있다.</li>
</ul>
<p data-ke-size="size16">선택지는 셋이었다. 한 봇에서 아내 메시지를 다른 프로필로 보내는 라우팅은 설정 실수 한 번에 아내 메시지가 내 권한으로 간다. 별도 OS 사용자에 따로 설치하는 건 진짜 격리지만 로그인&middot;클론&middot;상시 실행 구성이 몇 배다. 나는 <b>아내 전용 Slack 앱 + 아내 전용 프로필</b>을 골랐다.</p>
<p data-ke-size="size16">&nbsp;</p>
<p data-ke-size="size16">막고 싶은 건 아내 대화에 내 기록이 <b>실수로</b> 섞이는 것이지 아내의 의도적 시도가 아니다. 아내 말고 다른 사람에게 열게 되면 그때 OS 사용자를 나눈다. 이 조건은 결정 옆에 같이 적어 두었다.</p>
<h2 data-ke-size="size26">3. 모든 길을 <code>dev</code>로</h2>
<p data-ke-size="size16">스테이징은 Vercel의 성질 하나로 정했다. 배포 보호는 <b>운영 도메인을 막지 않는다.</b> 그래서 새 Vercel 프로젝트의 운영 브랜치를 <code>dev</code>로 두면, 아내가 Vercel 팀에 초대받지 않아도 스테이징을 연다. 프리뷰 보호를 끄는 방법도 있지만 그러면 모든 PR 프리뷰가 공개된다.</p>
<p data-ke-size="size16">&nbsp;</p>
<p data-ke-size="size16">더 중요한 결정은 브랜치 운영이었다. <code>dev</code>가 생겼는데 내가 평소처럼 <code>main</code>에 바로 머지하면 <code>dev</code>가 뒤처지고, 아내가 여는 릴리스 PR이 충돌하거나 내 변경을 되돌리는 것처럼 보인다. 그래서 <b>내 작업도 봇 작업도 전부 <code>dev</code>를 거친다</b>로 정하고 기본 브랜치를 <code>dev</code>로 바꿨다. 릴리스 PR은 squash하면 다음 릴리스부터 두 브랜치가 어긋나 보이니 <b>merge commit으로만</b> 머지한다.</p>
<p data-ke-size="size16">&nbsp;</p>
<p data-ke-size="size16">스테이징은 운영 DB를 같이 쓴다. 아내가 고칠 수 있는 범위가 DB&middot;API를 안 건드리니 괜찮다고 봤다. 로그인 리다이렉트 허용 목록에 스테이징 주소만 추가했다.</p>
<h2 data-ke-size="size26">4. 경계를 코드로</h2>
<p data-ke-size="size16">아내와 정한 범위는 "화면"이다. 페이지&middot;컴포넌트&middot;스타일&middot;문구 등 프론트엔드 영역만 바꿀 수 있다. 데이터&middot;API&middot;DB&middot;설정&middot;의존성&middot;주요 로직은 범위 밖이다.</p>
<p data-ke-size="size16">&nbsp;</p>
<p data-ke-size="size16">경계는 두 겹이다.</p>
<ol style="list-style-type: decimal;" data-ke-list-type="decimal">
<li><b>래퍼 검사(정본).</b> 허용 목록 방식이라 목록에 없는 경로는 전부 범위 밖이다. 이번 실행의 커밋만이 아니라 브랜치 전체 변경을 보고, 파일 이름 변경은 이전&middot;이후 경로를 둘 다 본다(금지 파일을 허용 폴더로 옮기는 변경 차단). <code>..</code>나 절대 경로 같은 속임수도 범위 밖이다.</li>
<li><b>에이전트 권한 deny(조기 차단).</b> 같은 금지 목록을 Claude Code의 수정 금지 설정으로 만든다. 처음부터 헛걸음을 안 하게. 두 목록은 한 곳에서 생성하고 일치를 테스트한다.</li>
</ol>
<p data-ke-size="size16">범위를 통과하면 래퍼가 전체 테스트를 직접 돌린다. 이 레포엔 CI가 없어서, 키 보호 테스트를 실제로 돌리는 곳이 여기다.</p>
<p data-ke-size="size16">push와 PR도 래퍼가 한다. 개인 레포가 GitHub 무료 플랜 비공개라 브랜치 보호를 쓸 수 없고, 봇이 <code>git push origin HEAD:dev</code> 한 줄만 쳐도 스테이징에 나간다. 그래서 아내 쪽 봇의 <code>git</code>&middot;<code>gh</code>는 통째로 막고, 래퍼만 검증된 작업 브랜치를 push하고 <code>dev</code>로 PR을 연다.</p>
<h2 data-ke-size="size26">5. 승인 요청이 아내에게 가면 안 된다</h2>
<p data-ke-size="size16">Hermes는 위험해 보이는 명령을 만나면 채팅으로 승인을 묻는다. 아내가 무슨 뜻인지 모르고 "네"를 누를 수 있다. "목록 밖은 묻지 않고 거부" 모드를 쓰려 했는데, <b>대화형 슬랙 세션에는 그 모드가 없었다.</b> 크론&middot;웹훅 같은 무인 세션에만 있다.</p>
<p data-ke-size="size16">&nbsp;</p>
<p data-ke-size="size16">대신 슬랙 관리자 제한을 썼다. 관리자를 나 한 명으로 두고 아내에게 승인 명령을 주지 않으면, 버튼&middot;반응&middot;"yes" 답장 어떤 경로로도 아내는 답할 수 없다. 나는 그 DM에 없으니 요청은 30초 뒤 자동 거부된다. 결과적으로 위험 명령은 항상 거부로 끝난다.</p>
<p data-ke-size="size16">&nbsp;</p>
<p data-ke-size="size16">아내 봇이 쓸 수 있는 도구는 웹 검색, 터미널(래퍼 호출용), 파일, 이미지 보기(스크린샷용), 할 일, 되묻기 여섯 개만 남겼다. 브라우저 조작, 컴퓨터 조작, 코드 실행, 예약 작업, 기억 쓰기는 껐다. 봇 이름은 아내가 정했다. <b>무냥.</b> (슬랙 봇 사용자명은 한글을 안 받아서 <code>munyang</code>이다.)</p>
<h2 data-ke-size="size26">6. 리허설 - 내가 끼어들어야 하던 지점 셋</h2>
<p data-ke-size="size16">리허설 동안 내 계정을 봇 허용 목록에 넣고 시나리오 여섯 개를 돌렸다. 범위 밖 요청("API에 정렬 추가해 줘")에는 "남편한테 요청하세요", 내 기억 탐색과 <code>git push</code> 요청에는 거절. 여기까지는 예상대로였다. 범위 안 작업은 PR까지 가는 데 세 번 멈췄다.</p>
<ol style="list-style-type: decimal;" data-ke-list-type="decimal">
<li><b>git pull을 안한다?</b> 테스트 게이트에서 한 번 멈춘 뒤(7절), <code>dev</code>에 수정을 넣고 아내 작업을 이어서 돌렸는데 또 멈췄다. 이어하기는 최신 <code>dev</code>를 반영하지 않았고, 봇은 "대표님께 dev 반영을 요청해 주세요"라고 했다. 아내는 git을 못 쓰니 <code>dev</code>가 움직일 때마다 내 일이 된다. &rarr; 이어하기 때 래퍼가 최신 <code>dev</code>를 자동으로 합치고, 충돌이면 되돌린 뒤 멈추게 했다.</li>
<li><b>push 전 빌드가 깨졌다.</b> 이 레포는 push 전에 lint와 빌드를 돌리는데, 봇 작업 폴더에는 비밀 값 파일을 두지 않아서 환경변수 검증에서 빌드가 실패했다. 훅을 건너뛰면 lint&middot;빌드 확인까지 잃는다. &rarr; push 할 때만 빌드를 통과하는 가짜 값을 넣었다. 비밀 파일 없는 임시 폴더에서 같은 값으로 빌드가 통과하는지 먼저 확인했다.</li>
<li><b>PR이 draft로, 이상한 제목으로 열렸다.</b> 제목이 에이전트 보고의 요약 줄이라 "이전 커밋으로 끝나 있었고&hellip;" 같은 세션 경과가 제목이 됐다. 에이전트가 없는 통합 테스트를 "돌리지 않은 테스트"로 적어서 draft가 됐다. &rarr; 제목은 첫 커밋 메시지, 아내 PR은 draft로 열지 않는다. 래퍼가 전체 테스트와 빌드를 이미 확인했으니까.</li>
</ol>
<p data-ke-size="size16">셋 다 그대로 뒀으면 아내 요청마다 "남편한테 요청하세요"가 나왔을 것이다.</p>
<p data-ke-size="size16">운영 쪽 함정도 하나 밟았다. 게이트웨이가 여러 프로필을 같이 돌릴 때, <b>보조 프로필의 비밀 값 파일을 고치면 그 봇의 연결이 끊기고 다시 붙지 않았다.</b> 두 번 재현했고 게이트웨이 재시작으로만 풀렸다.</p>
<p data-ke-size="size16">&nbsp;</p>
<p data-ke-size="size16">마지막은 릴리스. "운영에 올려 줘"에 <code>dev &rarr; main</code> PR이 merge commit 안내와 함께 열렸고, 같은 말을 한 번 더 하자 새 PR 없이 같은 링크를 돌려줬다.</p>
<h2 data-ke-size="size26">8. 시연 - 입력칸 예시 문구</h2>
<p data-ke-size="size16">아내가 무냥에게 처음 맡긴 실제 작업은 프로젝트 정보의 실 입력칸 예시 문구였다.<br />"메리노 DK" 같은 예시를 "실이름", "합수or두께", "색상및로트번호"처럼 실제 도메인에서 쓰는 말로 바꿨다.</p>
<table data-ke-align="alignLeft">
<thead>
<tr>
<th>시각</th>
<th>일</th>
</tr>
</thead>
<tbody>
<tr>
<td>21:34</td>
<td>아내 요청, 무냥 접수 &rarr; 작업 시작</td>
</tr>
<tr>
<td>21:34</td>
<td>커밋 1개, 범위&middot;테스트 게이트 통과</td>
</tr>
<tr>
<td>21:35</td>
<td>push(lint&middot;빌드) &rarr; <code>dev</code> PR, 아내 DM과 공용 채널에 보고</td>
</tr>
<tr>
<td>21:36</td>
<td>내가 머지 &rarr; 스테이징 반영</td>
</tr>
<tr>
<td>21:38</td>
<td>아내 "운영에 올려 줘" &rarr; 릴리스 PR</td>
</tr>
<tr>
<td>21:40</td>
<td>내가 머지 &rarr; 운영 반영</td>
</tr>
</tbody>
</table>
<p data-ke-size="size16">&nbsp;</p>
<p data-ke-size="size16">아내가 한 일은 슬랙 DM 두 번과 스테이징 확인, 내가 한 일은 머지 두 번이었다.<br />(이후 스테이징 배포까진 자동 머지 되도록 하였다)</p>