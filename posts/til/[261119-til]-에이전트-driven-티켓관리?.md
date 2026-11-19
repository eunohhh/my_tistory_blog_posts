<h2 data-ke-size="size26">백로그/티켓관리를 장기 기억 저장소 옆에</h2>
<h2 data-ke-size="size26">TL;DR</h2>
<p data-ke-size="size16">**"기억에 백로그를 쌓지 않는다"는 규칙이 있었는데도 할 일은 기억에 섞여 들어왔다.<br />규칙이 약해서가 아니라 규칙 자체가 실제 업무 패턴을 커버하지 못했기 때문이다.<br /><code>원리/원칙</code> 으로 기억할 것과, <code>할 일 목록</code> 으로 기억할 것은 일상 속에 반드시 섞여있다.<br />그래서 후자인 <code>할 일 목록</code> 을 저장할 자리를 만들기로 했다.</p>
<ul style="list-style-type: disc;" data-ke-list-type="disc">
<li>열린 이슈를 정리하다가 확인한 것: 9~10월에 만든 쓰기 규칙이 효과를 냈다. 10-08 이후 새 기억 292건 중 2,000자 초과는 1건뿐이다. 그런데 같은 기간, 기억 하나가 "백로그 목록"을 품고 자라 있었다.</li>
<li>팀에 Plane이 들어오면서 업무 티켓의 정본이 생겼다. 남은 것은 개인 프로젝트의 할 일이었고, 그 자리를 our-memory 서버 안의 <b>별도 표</b>로 만들었다. 메모리 검색은 그 표를 보지 않는다.</li>
<li>벡터는 붙이지 않았다. 할 일은 의미가 아니라 구조(프로젝트&middot;상태&middot;목표일)로 꺼낸다. 다시 붙일 조건을 같은 자리에 적었다.</li>
<li>설계 &rarr; 계획 &rarr; TDD &rarr; 배포 &rarr; 지침 반영 &rarr; Hermes 연결까지 하루에 끝냈다. 첫 실사용은 레포 19개를 훑어 티켓 44건을 뽑는 일이었다.</li>
</ul>
<h2 data-ke-size="size26">1. 출발 - 이슈 정리가 보여 준 두 가지</h2>
<p data-ke-size="size16">오늘은 our-memory 레포에 열려 있던 이슈 두 개를 보는 것으로 시작했다. 둘 다 9월 초에 연 것이다.</p>
<p data-ke-size="size16">&nbsp;</p>
<p data-ke-size="size16"><b>#5 "응답이 너무 크다".</b> 9월 5일에 <code>list_memories(30)</code> 응답이 64KB로 툴 출력 한도를 넘었고, 본문이 "한 문장" 계약을 벗어나 길어지고 있다는 이슈였다. 미리보기 분리, 상한 축소 같은 후보 넷을 적어 두고 결정을 미뤘다.</p>
<p data-ke-size="size16">닫기 전에 지금 코퍼스를 다시 쟀다.</p>
<table data-ke-align="alignLeft">
<thead>
<tr>
<th>&nbsp;</th>
<th>09-05</th>
<th>11-18</th>
</tr>
</thead>
<tbody>
<tr>
<td>총 건수</td>
<td>262</td>
<td>942</td>
</tr>
<tr>
<td>2,000자 초과</td>
<td>36</td>
<td>86</td>
</tr>
<tr>
<td>중앙값</td>
<td>627자</td>
<td>578자</td>
</tr>
<tr>
<td>최대</td>
<td>7,830자</td>
<td>3,986자</td>
</tr>
<tr>
<td>10-08 이후 신규</td>
<td>&mdash;</td>
<td>292건, 중앙값 470자, 2,000자 초과 <b>1건</b></td>
</tr>
</tbody>
</table>
<p data-ke-size="size16">&nbsp;</p>
<p data-ke-size="size16">장문 86건은 거의 다 예전 것이다. 새로 쓰는 기억은 이미 짧다. 장문 분할(10-08)과 "사실 하나당 기억 하나" 쓰기 규칙이 일을 했다. 후보 A~D는 증상이 없어 진행하지 않고, 측정을 코멘트로 남기고 닫았다. <b>#14(근접 중복 임계값 재보정)</b> 는 이슈 본문의 판단이 그대로 유효해서 보류했다. 틀린 방향이 안전한 쪽이고, 라벨 없이 옮기면 감으로 옮기는 것이다.</p>
<p data-ke-size="size16">&nbsp;</p>
<p data-ke-size="size16">여기까지는 "9~11월 설정에 만족하고 있다"는 감각을 숫자로 확인한 것이다. 그런데 오늘 진짜 하고 싶었던 이야기는 따로 있었다.</p>
<h3 data-ke-size="size23">"기억해"를 말할 때마다 붙던 고민</h3>
<p data-ke-size="size16">팀에 Plane이 들어왔다. 티켓용 도구인데 페이지 기능이 있어 팀 단위 장기 기억처럼도 쓰인다. 그걸 쓰면서 our-memory의 약한 자리가 보였다. <b>백로그와 티켓</b>이다. "기억해줘"를 부탁하면서도 "이건 백로그 성격인데 넣어도 되나"라는 고민이 계속 붙었다.</p>
<p data-ke-size="size16">&nbsp;</p>
<p data-ke-size="size16">이 고민에는 이미 답이 있었다. 9월 18일에 "our-memory에는 백로그를 쌓지 않는다"고 정했다. 업무와 개인 백로그가 섞이면 검색이 망가지니, "다음에 할 일"은 각 프로젝트의 로컬 파일 메모리로 보낸다는 라우팅이었다.</p>
<p data-ke-size="size16">&nbsp;</p>
<p data-ke-size="size16">그래서 실제로 지켜졌는지 찾아봤다. 고민했던 실제 사례(실기기에 앱을 설치해 테스트하기, 적어 둔 날부터 실제로 한 날까지 8일)를 recall하자, 그 건이 <b>이미 기억 안에</b> 들어 있었다. 10-21에 갱신된 "체크포인트" 기억 하나가 오래 갈 결정(안드로이드 권한 방식, 정본 문서 경로)과 백로그("목표 11-07 실기기 설치", "남은 순서 ①②③④", "미해결: 로그인 Unknown error")를 한 행에 담고 있었다. 9월 14일에 상태성 기억 29건을 읽고 찾은 문제(93%가 원리와 섞여 있다)가 같은 모양으로 재발한 것이다.</p>
<hr data-ke-style="style1" />
<h2 data-ke-size="size26">2. 판단 - 금지 말고 자리를 만든다</h2>
<p data-ke-size="size16">규칙은 있었다. 지켜지지 않았다. 네 번째 기록에서 배운 것이 바로 이 상황이다. <b>지켜지지 않는 규칙 위에 규칙을 더 쌓는 것은 처방이 아니다.</b> 그때는 신호를 결정론적 경로(push 훅)로 옮겼다. 이번에는 무엇을 옮겨야 하나.</p>
<p data-ke-size="size16">&nbsp;</p>
<p data-ke-size="size16">할 일이 기억으로 새어 들어온 이유는 단순했다.<br />라우팅이 보낸 곳(로컬 파일 메모리)이 할 일의 자리로 약했다.</p>
<ul style="list-style-type: disc;" data-ke-list-type="disc">
<li>맥 두 대 사이에 동기화되지 않는다.</li>
<li>프로젝트별로 흩어져 있어 한눈에 볼 수 없다.</li>
<li>Claude Code 밖(데스크톱 앱, 웹, ChatGPT, Hermes)에서는 보이지 않는다.</li>
</ul>
<p data-ke-size="size16">갈 곳이 마땅치 않으니 할 일은 어디서든 보이는 유일한 곳, 장기 기억으로 갔다.<br />그래서 처방은 금지를 강화하는 게 아니라 <b>할 일(티켓)이 갈 자리를 만드는 것</b>이었다.</p>
<p data-ke-size="size16">9월과 달라진 것도 있었다. "업무와 개인이 섞인다"는 근거의 절반은 Plane이 가져갔다.</p>
<p data-ke-size="size16"><br />업무 할 일의 정본은 이제 Plane이다. 남은 범위는 개인 프로젝트로 좁혀졌다.</p>
<p data-ke-size="size16">착수 전에 확인한 전제가 하나 있다. <b>이미 있는 GitHub Issues로는 왜 안 되나.</b> 이 memory 레포도 #5, #14를 GitHub Issues로 관리하고 있었다. 답은 세 가지였고 셋 다 해당했다. 레포가 없는 아이디어를 둘 곳이 없다. 여러 프로젝트를 한 번에 보고 싶다. 어느 클라이언트에서든 MCP로 바로 쓰고 싶다.</p>
<hr data-ke-style="style1" />
<h2 data-ke-size="size26">3. 설계 - 같은 서버, 다른 표</h2>
<p data-ke-size="size16">방향은 대화 몇 번 만에 맞춰졌다.</p>
<h3 data-ke-size="size23">표를 나눈다</h3>
<p data-ke-size="size16">후보는 넷이었다.</p>
<table data-ke-align="alignLeft">
<thead>
<tr>
<th>후보</th>
<th>판단</th>
</tr>
</thead>
<tbody>
<tr>
<td>같은 서버에 <code>memory.tickets</code> 표 + 전용 도구</td>
<td><b>채택</b></td>
</tr>
<tr>
<td>별도 MCP 엔드포인트</td>
<td>토큰&middot;커넥터&middot;기기 설정이 두 벌이 된다</td>
</tr>
<tr>
<td><code>memories</code>에 <code>kind</code> 컬럼</td>
<td>기억을 읽는 SQL 25곳에 전부 필터를 걸어야 한다</td>
</tr>
<tr>
<td>GitHub Issues 모아 보기</td>
<td>레포 없는 아이디어, 비 Claude Code 클라이언트를 못 채운다</td>
</tr>
</tbody>
</table>
<p data-ke-size="size16">&nbsp;</p>
<p data-ke-size="size16">세 번째를 버린 근거는 9월에 이미 한 번 쓴 것이다. 지운 기억을 보관하는 <code>memory_history</code>를 만들 때도 <code>archived_at</code> 컬럼 대신 별도 표를 택했다. 한 곳만 필터를 빠뜨려도 지운 기억이 검색에 조용히 되살아나기 때문이다. 표를 나누면 읽기 경로는 한 줄도 바뀌지 않는다.</p>
<h3 data-ke-size="size23">벡터는 붙이지 않는다</h3>
<p data-ke-size="size16">새 표를 만들면 "그쪽도 벡터를 해야 하나"가 바로 걸린다.<br />여기도 이미 안쓰는 쪽으로 생각하고 있었고, 근거는 이렇게 정리됐다.</p>
<ul style="list-style-type: disc;" data-ke-list-type="disc">
<li><b>꺼내는 방식이 다르다.</b> 기억은 "이 상황에 관련된 과거 판단"을 의미로 찾는다. 할 일은 "이 프로젝트의 열린 것", "목표일 가까운 것"처럼 구조로 찾는다.</li>
<li><b>규모가 작고, 내가 쓴 단어로 다시 찾는다.</b> 키워드는 기억과 같은 한국어 바이그램 색인 함수를 그대로 재사용하면 된다.</li>
<li><b>붙이면 따라오는 것이 많다.</b> 쓰기마다 임베딩 호출, 백필 크론 확장, 티켓용 평가셋.</li>
</ul>
<p data-ke-size="size16">그리고 <b>빈 컬럼을 미리 만들지 않았다.</b> 첫 번째 기록의 제목이 "embedding 컬럼을 만들어두고 17일을 비워뒀다"였다. 대신 다시 붙일 조건을 결정과 같은 자리에 적었다. 키워드로 못 찾은 티켓이 실제로 나오거나, 비슷한 티켓 경고가 아쉬워지거나, recall이 관련 티켓도 보여 주기를 원하게 될 때다.</p>
<h3 data-ke-size="size23">도구를 기능별로 나눈다</h3>
<p data-ke-size="size16"><code>ticket_add</code>, <code>ticket_list</code>, <code>ticket_update</code>를 따로 등록했다. 이건 같은 날 팀에서 쓰는 에이전트(Hermes)에 Plane MCP를 붙이며 겪은 일에서 왔다. Hermes의 <code>tools.include</code>는 도구 <b>이름</b> 단위로만 거른다. Plane MCP는 조회와 추가가 한 도구에 묶여 있어서, 조회만 주고 싶었는데 그 도구를 통째로 빼야 했다. 집에서 돌리는 개인 Hermes에게 "읽기만" 주려면 읽기가 독립된 도구여야 한다.</p>
<h3 data-ke-size="size23">티켓 한 건의 모양</h3>
<p data-ke-size="size16">실제 사례에서 읽은 모양 그대로다. 한 줄짜리 행동, 프로젝트 소속, 목표일이 붙기도 하고(날짜, 또는 "다음에 그 기기를 만질 수 있을 때" 같은 조건), 며칠에서 몇 주를 기다렸다 끝나며, 끝나면 닫되 기록은 남는다. 상태는 <code>open</code> / <code>done</code> / <code>dropped</code> 셋이고, 담당자&middot;우선순위&middot;라벨 같은 건 넣지 않았다.</p>
<hr data-ke-style="style1" />
<h2 data-ke-size="size26">4. 반목표 - 돌아가도 실패인 것</h2>
<p data-ke-size="size16">설계 문서에 목표&middot;비목표와 별도로 <b>반목표</b>를 적었다. 기능이 돌아가더라도 이게 생기면 실패라는 목록이다. 이번 설계의 판단 대부분이 여기서 나왔다.</p>
<table data-ke-align="alignLeft">
<thead>
<tr>
<th>반목표</th>
<th>막는 장치</th>
</tr>
</thead>
<tbody>
<tr>
<td>티켓이 메모리 검색에 섞인다</td>
<td>별도 표 + 소스 수준 격리 테스트 + <code>db:eval</code> 무변화 확인</td>
</tr>
<tr>
<td>티켓이 교훈의 무덤이 된다</td>
<td>닫을 때 응답에 "남길 판단&middot;교훈이 있으면 remember로" 한 줄</td>
</tr>
<tr>
<td>에이전트가 사람이 쓴 내용을 지운다</td>
<td>본문은 덮어쓰지 않는다. 변경은 이전 값과 함께 본문 끝에 기록</td>
</tr>
<tr>
<td>our-memory가 Plane이 된다</td>
<td>필드를 늘리지 않는다. 한 줄로 적을 수 있어야 한다</td>
</tr>
</tbody>
</table>
<p data-ke-size="size16">&nbsp;</p>
<p data-ke-size="size16">두 번째가 9월 14일 문제의 뒷면이다. 작업하면서 얻은 판단이 티켓 본문에만 쌓이고 티켓과 함께 닫히면, 섞임 문제가 표만 바꿔 재발한다. 서버에는 LLM이 없으니 자동 추출은 하지 않고, 닫는 순간에 호출한 쪽에 상기시킨다.</p>
<p data-ke-size="size16">&nbsp;</p>
<p data-ke-size="size16">세 번째는 설계 검토에서 나온 질문으로 굳었다. 리뷰어가 물었다. "Hermes가 제목을 바꾸면 원래 제목은 어디 남나요?" 서버는 사람과 Hermes를 구분하지 못한다. 모든 클라이언트가 같은 토큰을 쓴다. 응답에 이전 제목을 보여 주는 건 소용이 없다. 그 응답은 Hermes가 받고 사라진다. 그래서 <b>서버가 이전 값을 본문 끝에 직접 적는다.</b></p>
<pre class="angelscript"><code>- 2026-11-20 제목 변경: &laquo;실기기 테스트&raquo; &rarr; &laquo;안드로이드 실기기 설치 확인&raquo;
- 2026-11-20 상태: open &rarr; done</code></pre>
<p data-ke-size="size16">&nbsp;</p>
<p data-ke-size="size16">이력 표도, 별도 도구도 없이 사람이 쓴 것을 지키는 가장 싼 방법이었다. 팀 Plane 페이지 API에 정했던 규칙("사람이 쓴 내용이 에이전트 때문에 사라지는 것은 실패")과 같은 원칙이다.</p>
<p data-ke-size="size16">&nbsp;</p>
<p data-ke-size="size16">같은 검토에서 하나 더 정했다. "14일째"는 <code>created_at</code> 기준이다. 메모를 하나 덧붙였다고 기다린 날수가 0으로 돌아가면 안 된다. 8일 기다린 일은 8일 기다린 것이다.</p>
<hr data-ke-style="style1" />
<h2 data-ke-size="size26">5. 첫 실사용 - 레포 19개에서 44건</h2>
<p data-ke-size="size16">티켓 표가 생긴 김에, 지금 관리하는 레포 전체를 훑어 시작 티켓을 채웠다. 머릿속에만 있던 일 일곱 가지도 같이 말했다. 입자 뷰 렌더링 단축, dependabot을 Hermes가 매주 처리하기, 패턴을 묶는 프로젝트 모델, UI 사용성 개선 두 건, 백엔드 리팩토링, 회고 원고와 DB 사이의 역방향 drift 해소.</p>
<p data-ke-size="size16">&nbsp;</p>
<p data-ke-size="size16">조사는 서로 의존하지 않아서 에이전트 4개에 나눠 병렬로 돌렸다. 각 에이전트에는 읽기 전용, 레포마다 확인할 것, 내가 말한 항목의 코드 근거를 찾아 올 것, 확실하지 않으면 추정이라고 표시할 것을 줬다. 4분 안팎으로 네 묶음이 돌아왔다.</p>
<p data-ke-size="size16">결과를 합쳐 후보 44건을 보여 주고, 빼거나 바꿀 것을 받은 뒤 등록했다. 열린 티켓은 프로젝트 16곳에 45건이 됐다.</p>
<p data-ke-size="size16">이 과정에서 좋았던 점 세 가지.</p>
<ul style="list-style-type: disc;" data-ke-list-type="disc">
<li><b>근거가 티켓 본문에 같이 들어갔다.</b> 파일 경로와 줄 번호, PR&middot;알림 번호, 수치. 나중에 작업을 시작할 때 다시 조사하지 않아도 된다.</li>
<li><b>순서가 있는 티켓은 서로의 id로 이었다.</b> 어드민의 축 전환이 끝나야 백엔드의 구 축을 지울 수 있다. 두 레포의 PR CI가 있어야 Hermes가 dependabot PR의 머지를 판단할 수 있다.</li>
<li><b>조사가 내 약점 패턴을 두 군데서 찾았다.</b> "임시로"를 만료 조건 없이 넣는 패턴이다. 하나는 걷을 날짜까지 적어 둔 임시 컬럼이 그 날짜를 3주 넘겨 남아 있었다. 다른 하나는 "구 앱이 보내는 동안만 남긴다"는 주석에 만료 조건이 아예 없었다. 둘 다 티켓이 됐다.</li>
</ul>
<p data-ke-size="size16">정리에만 며칠 걸렸을 일이었다.</p>