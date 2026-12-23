<h1>2026 Recap</h1>
<p data-ke-size="size16">한 해를 시간 순서로, 표로 정리한다.<br />개인 작업만...</p>
<h2 data-ke-size="size26">TL;DR</h2>
<ul style="list-style-type: disc;" data-ke-list-type="disc">
<li>내 백엔드를 띄워 놓고 한 해 내내 운영했다 (allrecords, 01-23~)</li>
<li>앱을 만들어 스토어 심사를 통과시켰고, 안드로이드에도 올렸다 (03-17 &middot; 10-20)</li>
<li>100만 행에 벡터 검색을 걸고, 인덱스를 재서 바꿨다 (05 &middot; 09-17)</li>
<li>게임 소켓 서버를 만들었다 (05-24)</li>
<li>에이전트가 쓰는 도구를 만들고, 그 도구를 매일 썼다 (our-memory, 08-02~)</li>
<li>내가 아닌 사람에게 에이전트 작업 경로를 열었다 (11-21)</li>
<li>모르는 사람이 가입할 수 있는 서비스를 열었다 (코-사이, 12-11)</li>
</ul>
<h2 data-ke-size="size26">표로 정리</h2>
<h3 data-ke-size="size23"><br />겨울 (1~3월) - ubuntu, openclaw, allrecords</h3>
<table data-ke-align="alignLeft">
<thead>
<tr>
<th style="width: 74px;">날짜</th>
<th style="width: 236px;">무엇</th>
<th style="width: 503px;">내용</th>
<th style="width: 36px;">관련 글</th>
</tr>
</thead>
<tbody>
<tr>
<td style="width: 74px;">01-23</td>
<td style="width: 236px;">allrecords 시작</td>
<td style="width: 503px;">2025년 하반기 내내 NestJS를 공부만 하다가 "진짜로 운영해 보고 싶다"가 동기였다. 첫날 커밋이 terraform과 배포 스크립트였고 메시지가 "배포 완료"다</td>
<td style="width: 36px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 74px;">1월 말</td>
<td style="width: 236px;">우분투 + openclaw 세팅</td>
<td style="width: 503px;">집에 있던 윈도우 데스크탑에 우분투를 깔고 openclaw를 세팅했다. 올해의 시작으로 기억하는 일이다</td>
<td style="width: 36px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 74px;">02-07</td>
<td style="width: 236px;">첫 historian 노트</td>
<td style="width: 503px;">2월 초부터 매일 볼트에 노트를 쓰는 cron성 잡을 돌리기 시작했다. 그 뒤로 끊기지 않아 12-22까지 306편이 쌓였다</td>
<td style="width: 36px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 74px;">02-14</td>
<td style="width: 236px;">WebGPU 블랙홀 첫 실험</td>
<td style="width: 503px;">eunoh-dev에 처음 들어갔다. 가을의 vgpu 연작으로 이어지는 첫 점이다</td>
<td style="width: 36px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 74px;">03-02</td>
<td style="width: 236px;">allrecords 앱&middot;어드민&middot;웹 레포</td>
<td style="width: 503px;">백엔드 하나에서 네 레포로 늘었다</td>
<td style="width: 36px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 74px;">03-05</td>
<td style="width: 236px;">App Store 심사 대응</td>
<td style="width: 503px;">심사 요건인 계정 삭제 엔드포인트를 넣었다</td>
<td style="width: 36px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 74px;">03-17</td>
<td style="width: 236px;">iOS 앱 출시</td>
<td style="width: 503px;">App Store에 unlisted로 나갔고 아내와 둘이 쓰기 시작했다</td>
<td style="width: 36px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 74px;">3월 무렵</td>
<td style="width: 236px;">ECS 철거</td>
<td style="width: 503px;">비용 때문에 ECS를 이틀 만에 걷어냈다</td>
<td style="width: 36px;">&nbsp;</td>
</tr>
</tbody>
</table>
<h3 data-ke-size="size23"><br />봄 (4~6월) - personas, mini-fps, hermes</h3>
<table data-ke-align="alignLeft">
<thead>
<tr>
<th style="width: 79px;">날짜</th>
<th style="width: 214px;">무엇</th>
<th style="width: 511px;">내용</th>
<th style="width: 46px;">관련 글</th>
</tr>
</thead>
<tbody>
<tr>
<td style="width: 79px;">04-20</td>
<td style="width: 214px;">옵시디언 볼트 재편</td>
<td style="width: 511px;">옵시디언 볼트를 source &rarr; review &rarr; wiki 구조로 다시 짰다. algorithm-primer도 같은 주에 자리를 잡았다</td>
<td style="width: 46px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 79px;">04-23</td>
<td style="width: 214px;">feed-capture</td>
<td style="width: 511px;">우분투에서 돌기 시작했다. historian &middot; feed-capture &middot; algorithm-primer 세 잡이 지금 맥미니 잡 체제의 원형이다</td>
<td style="width: 46px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 79px;">05-02</td>
<td style="width: 214px;">personas 시작</td>
<td style="width: 511px;">"대용량 데이터를 다뤄 보고 싶다"가 출발이었다. NVIDIA Nemotron-Personas-Korea 약 100만 행을 임베딩해 pgvector로 색인하고 NestJS API로 검색하게 했다. 1만 건으로 먼저 재고, 추정기를 만든 다음 100만으로 넓혔다</td>
<td style="width: 46px;"><a href="https://ifelseif.tistory.com/343" target="_blank" rel="noopener">참조</a></td>
</tr>
<tr>
<td style="width: 79px;">05-05</td>
<td style="width: 214px;">personas 백엔드와 화면</td>
<td style="width: 511px;">하루에 백엔드와 eunoh-dev의 <code>/labs/personas</code>가 붙었다. 벡터 임베딩을 손으로 익힌 것이 이때다</td>
<td style="width: 46px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 79px;">05-24</td>
<td style="width: 214px;">mini-fps와 game-server</td>
<td style="width: 511px;">같은 날 allrecords-backend 안에 game-server가 생겼고 이튿날 EC2에 함께 배포됐다. 서버 권위 이동과 WebSocket을 여기서 처음 다뤘다</td>
<td style="width: 46px;"><a href="https://ifelseif.tistory.com/346" target="_blank" rel="noopener">참조</a></td>
</tr>
<tr>
<td style="width: 79px;">5월</td>
<td style="width: 214px;">TIL 12편</td>
<td style="width: 511px;">한 해 중 가장 많은 달이다</td>
<td style="width: 46px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 79px;">6월</td>
<td style="width: 214px;">poguenko 57커밋</td>
<td style="width: 511px;">한 번 달렸다가 7월 말에 멈췄다</td>
<td style="width: 46px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 79px;">06-21</td>
<td style="width: 214px;">우분투 &rarr; 맥미니, openclaw &rarr; Hermes</td>
<td style="width: 511px;">잡들을 우분투 PC에서 집 맥미니로 옮겼고 엔진도 바뀌었다. historian 역할은 Hermes가 이어받았고 personas도 같이 왔다. 6월 historian이 16편으로 다른 달의 절반인 것이 이 이사의 흔적이다</td>
<td style="width: 46px;">&nbsp;</td>
</tr>
</tbody>
</table>
<h3 data-ke-size="size23"><br />여름 (7~9월) - our-memory, 측정</h3>
<table data-ke-align="alignLeft">
<thead>
<tr>
<th style="width: 85px;">날짜</th>
<th style="width: 173px;">무엇</th>
<th style="width: 531px;">내용</th>
<th style="width: 62px;">관련 글</th>
</tr>
</thead>
<tbody>
<tr>
<td style="width: 85px;">7월</td>
<td style="width: 173px;">조용한 달(시험준비)</td>
<td style="width: 531px;">시험준비했다.</td>
<td style="width: 62px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 85px;">08-02</td>
<td style="width: 173px;">our-memory 시작</td>
<td style="width: 531px;">첫날 커밋에 인증과 "AI 실행 절차"라고 적은 기기 연결 문서가 있다. 처음부터 사용자가 사람이 아니라 에이전트였다. 도메인과 DB를 allrecords와 같이 쓴다. personas에서 익힌 임베딩과 allrecords에서 익힌 운영이 이 자리에서 만났다</td>
<td style="width: 62px;"><a href="https://ifelseif.tistory.com/356" target="_blank" rel="noopener">참조</a></td>
</tr>
<tr>
<td style="width: 85px;">08-15</td>
<td style="width: 173px;">doltop(돌탑) 스펙</td>
<td style="width: 531px;">eunoh-dev가 연구실이 됐다. 8월 276 &middot; 9월 261 &middot; 10월 207커밋으로, 2년 된 레포의 절반 가까이가 이 석 달에 있다</td>
<td style="width: 62px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 85px;">08-19</td>
<td style="width: 173px;">하이브리드 검색</td>
<td style="width: 531px;">한국어 바이그램 키워드 검색과 하이브리드(RRF)를 얹었다. 2주 뒤 "하이브리드가 벡터 단독보다 나빠졌다"는 것을 재서 고쳤다</td>
<td style="width: 62px;"><a href="https://ifelseif.tistory.com/362" target="_blank" rel="noopener">참조</a></td>
</tr>
<tr>
<td style="width: 85px;">9월 초</td>
<td style="width: 173px;">mini-fps 설원</td>
<td style="width: 531px;">겨울 설원으로 다시 칠했다</td>
<td style="width: 62px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 85px;">09-07</td>
<td style="width: 173px;">allrecords 가족 확대 설계</td>
<td style="width: 531px;">아내와 둘이 쓰던 앱을 친가&middot;처가로 넓히는 계획이다. 첫 작업을 기능이 아니라 데이터 백필로 정했고, 09-08에 0단계가 프로덕션에 들어갔다</td>
<td style="width: 62px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 85px;">09-14</td>
<td style="width: 173px;">fourplay 개편</td>
<td style="width: 531px;">3모델 병렬 응답으로 갈아엎었다</td>
<td style="width: 62px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 85px;">09-17</td>
<td style="width: 173px;">personas halfvec 전환</td>
<td style="width: 531px;">맥미니 램이 8GB라 7.8GB짜리 IVFFlat 인덱스가 캐시에 들어가지 않아 끝내 웜이 되지 않았다. halfvec 표현식 인덱스(3.9GB)로 바꾸니 recall과 지연이 둘 다 나아졌다</td>
<td style="width: 62px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 85px;">09-17</td>
<td style="width: 173px;">같은 날의 사고</td>
<td style="width: 531px;">앱을 다시 배포하지 않은 채 옛 인덱스를 지워 검색을 101초짜리 500으로 만들었다. ANALYZE는 63분에서 32초로 줄였다</td>
<td style="width: 62px;"><a href="https://ifelseif.tistory.com/359" target="_blank" rel="noopener">참조</a></td>
</tr>
<tr>
<td style="width: 85px;">09-21</td>
<td style="width: 173px;">claude-config &middot; retrospective</td>
<td style="width: 531px;">두 레포가 같은 날 생겼다. retrospective는 이틀 30세션에 84개 레포를 훑어 서사 39편, 결정 카드 102장, 원칙 11개를 남겼다</td>
<td style="width: 62px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 85px;">09-30</td>
<td style="width: 173px;">vgpu 블랙홀 세 번째</td>
<td style="width: 531px;">vgpu로 블랙홀 세 번째 판을 만들었다</td>
<td style="width: 62px;"><a href="https://ifelseif.tistory.com/361" target="_blank" rel="noopener">참조</a></td>
</tr>
</tbody>
</table>
<h3 data-ke-size="size23"><br />가을&middot;겨울 (10~12월) - 운영~</h3>
<table style="height: 624px;" data-ke-align="alignLeft">
<thead>
<tr style="height: 20px;">
<th style="width: 86px; height: 20px;">날짜</th>
<th style="width: 171px; height: 20px;">무엇</th>
<th style="width: 498px; height: 20px;">내용</th>
<th style="width: 96px; height: 20px;">관련 글</th>
</tr>
</thead>
<tbody>
<tr style="height: 19px;">
<td style="width: 86px; height: 19px;">10-03</td>
<td style="width: 171px; height: 19px;">수학 재학습</td>
<td style="width: 498px; height: 19px;">로드맵을 썼다. 공부를 다시 시작했다</td>
<td style="width: 96px; height: 19px;">&nbsp;</td>
</tr>
<tr style="height: 38px;">
<td style="width: 86px; height: 38px;">10월</td>
<td style="width: 171px; height: 38px;">기억 훅</td>
<td style="width: 498px; height: 38px;">세션 시작 때 기억을 밀어 넣는 훅을 만들었다. 기억을 꺼내 쓰게 만드는 장치를 건 첫 걸음이다</td>
<td style="width: 96px; height: 38px;"><a href="https://ifelseif.tistory.com/364" target="_blank" rel="noopener">참조</a></td>
</tr>
<tr style="height: 19px;">
<td style="width: 86px; height: 19px;">10-20</td>
<td style="width: 171px; height: 19px;">allrecords 안드로이드</td>
<td style="width: 498px; height: 19px;">1.5.0을 Google Play 내부 테스트 트랙에 올렸다</td>
<td style="width: 96px; height: 19px;">&nbsp;</td>
</tr>
<tr style="height: 19px;">
<td style="width: 86px; height: 19px;">10-20</td>
<td style="width: 171px; height: 19px;">vault-automation 레포</td>
<td style="width: 498px; height: 19px;">맥미니 잡 스크립트를 레포 하나로 모았다</td>
<td style="width: 96px; height: 19px;">&nbsp;</td>
</tr>
<tr style="height: 19px;">
<td style="width: 86px; height: 19px;">10-25</td>
<td style="width: 171px; height: 19px;">nanogpt</td>
<td style="width: 498px; height: 19px;">레포를 만들었다</td>
<td style="width: 96px; height: 19px;">&nbsp;</td>
</tr>
<tr style="height: 38px;">
<td style="width: 86px; height: 38px;">10월</td>
<td style="width: 171px; height: 38px;">gpuwebproject &middot; vgpu</td>
<td style="width: 498px; height: 38px;">gpuwebproject를 Next 16 툴체인으로 갈아엎었고 vgpu로 블랙홀 네 번째 판을 냈다</td>
<td style="width: 96px; height: 38px;">&nbsp;</td>
</tr>
<tr style="height: 19px;">
<td style="width: 86px; height: 19px;">10월 말</td>
<td style="width: 171px; height: 19px;">발표</td>
<td style="width: 498px; height: 19px;">회사 월간미팅에서 15분 발표를 했다</td>
<td style="width: 96px; height: 19px;"><a href="https://ifelseif.tistory.com/368" target="_blank" rel="noopener">참조</a></td>
</tr>
<tr style="height: 19px;">
<td style="width: 86px; height: 19px;">11-01</td>
<td style="width: 171px; height: 19px;">doltop 방향</td>
<td style="width: 498px; height: 19px;">WebGPURenderer 전환으로 정했다</td>
<td style="width: 96px; height: 19px;">&nbsp;</td>
</tr>
<tr style="height: 57px;">
<td style="width: 86px; height: 57px;">11-07</td>
<td style="width: 171px; height: 57px;">친가 테스트</td>
<td style="width: 498px; height: 57px;">계획대로 친가 가족 안드로이드에서 실제 테스트를 했다. 기능은 대부분 돌았지만 iOS와 안드로이드의 미세한 차이를 고려하지 못해 가족들의 경험은 좋지 않았다. 아내와 나는 계속 잘 쓰고 있다</td>
<td style="width: 96px; height: 57px;">&nbsp;</td>
</tr>
<tr style="height: 19px;">
<td style="width: 86px; height: 19px;">11월</td>
<td style="width: 171px; height: 19px;">기억과 티켓 분리</td>
<td style="width: 498px; height: 19px;">할 일을 기억에서 떼어 티켓으로 옮겼다</td>
<td style="width: 96px; height: 19px;"><a href="https://ifelseif.tistory.com/369" target="_blank" rel="noopener">참조</a></td>
</tr>
<tr style="height: 19px;">
<td style="width: 86px; height: 19px;">11-19</td>
<td style="width: 171px; height: 19px;">집 맥미니 세팅</td>
<td style="width: 498px; height: 19px;">관리 레포 작업 기기로 세팅했다</td>
<td style="width: 96px; height: 19px;">&nbsp;</td>
</tr>
<tr style="height: 19px;">
<td style="width: 86px; height: 19px;">11-21</td>
<td style="width: 171px; height: 19px;">아내 전용 Hermes(무냥)</td>
<td style="width: 498px; height: 19px;">Hermes가 사람 쪽으로 넓어졌다</td>
<td style="width: 96px; height: 19px;"><a href="https://ifelseif.tistory.com/370" target="_blank" rel="noopener">참조</a></td>
</tr>
<tr style="height: 57px;">
<td style="width: 86px; height: 57px;">11~12월</td>
<td style="width: 171px; height: 57px;">poguenko 재개</td>
<td style="width: 498px; height: 57px;">9월 말에 모바일 터치를 손보며 다시 움직였고, 11월 226 &middot; 12월 552커밋(12-20까지)으로 올해 가장 가파른 봉우리가 됐다. 도안 규칙은 대부분 아내가 정했다</td>
<td style="width: 96px; height: 57px;">&nbsp;</td>
</tr>
<tr style="height: 19px;">
<td style="width: 86px; height: 19px;">12-06</td>
<td style="width: 171px; height: 19px;">코바늘 베타</td>
<td style="width: 498px; height: 19px;">코바늘을 자유 배치 방식의 베타로 내기로 했다</td>
<td style="width: 96px; height: 19px;">&nbsp;</td>
</tr>
<tr style="height: 19px;">
<td style="width: 86px; height: 19px;">12-08</td>
<td style="width: 171px; height: 19px;">MCP 먼저</td>
<td style="width: 498px; height: 19px;">앱 안 AI보다 MCP를 먼저 하기로 했다</td>
<td style="width: 96px; height: 19px;">&nbsp;</td>
</tr>
<tr style="height: 19px;">
<td style="width: 86px; height: 19px;">12-11</td>
<td style="width: 171px; height: 19px;">코-사이 오픈</td>
<td style="width: 498px; height: 19px;">가입을 받는 서비스로 열었다. 오픈 뒤 아흐레 동안 프로필 11개가 새로 생겼다</td>
<td style="width: 96px; height: 19px;">&nbsp;</td>
</tr>
<tr style="height: 38px;">
<td style="width: 86px; height: 38px;">12-16</td>
<td style="width: 171px; height: 38px;">our-memory 읽기 전용 토큰</td>
<td style="width: 498px; height: 38px;">외부 에이전트를 붙였다</td>
<td style="width: 96px; height: 38px;">&nbsp;</td>
</tr>
<tr style="height: 19px;">
<td style="width: 86px; height: 19px;">12-18</td>
<td style="width: 171px; height: 19px;">하네스 정리</td>
<td style="width: 498px; height: 19px;">풀 하네스를 걷고 reviewer 하나만 남겼다</td>
<td style="width: 96px; height: 19px;">&nbsp;</td>
</tr>
<tr style="height: 38px;">
<td style="width: 86px; height: 38px;">12-20</td>
<td style="width: 171px; height: 38px;">연간 recap 틀</td>
<td style="width: 498px; height: 38px;">retrospective에 연간 recap 층을 세웠다. 문장마다 기록을 인용하고 스크립트가 그 인용을 검사한다. 여섯 축의 판정을 확정했고 2027 가설을 직접 썼다</td>
<td style="width: 96px; height: 38px;">&nbsp;</td>
</tr>
<tr style="height: 38px;">
<td style="width: 86px; height: 38px;">12-22</td>
<td style="width: 171px; height: 38px;">볼트 2차 정리 &middot; 페이지네이션</td>
<td style="width: 498px; height: 38px;">세 기기의 볼트 경로를 <code>~/vault</code>로 통일했고, our-memory <code>list_memories</code>에 페이지네이션이 생겼다</td>
<td style="width: 96px; height: 38px;">&nbsp;</td>
</tr>
<tr style="height: 17px;">
<td style="width: 86px; height: 17px;">&nbsp;</td>
<td style="width: 171px; height: 17px;">&nbsp;</td>
<td style="width: 498px; height: 17px;">&nbsp;</td>
<td style="width: 96px; height: 17px;">&nbsp;</td>
</tr>
</tbody>
</table>
<h2 data-ke-size="size26">2027 목표</h2>
<p data-ke-size="size16">살아남자...!</p>