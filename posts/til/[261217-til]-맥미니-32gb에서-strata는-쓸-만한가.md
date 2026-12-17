<h1 data-heading="32GB 맥미니에서 57B 모델 돌리기">32GB 맥미니에서 57B 모델 돌리기</h1>
<h3 data-heading="Strata는 쓸 만한가" data-ke-size="size23">Strata는 쓸 만한가</h3>
<p data-ke-size="size16">회사에서 요즘 다들 한다는 AX 어쩌구를 하기 시작했는데(배경이야기 생략...) 로컬 모델을 쓸 일이 생겼다. 모델이 돌 곳은 맥미니(M6, 32GB) 였다. 데이터가 사무실 밖으로 나가지 않는 조건이 필요했다.</p>
<p data-ke-size="size16">모델 서빙 도구로 <b>Strata</b>를 쓰게되었다. 찾아보니 "M6 32GB에서는 띄울 수만 있지 제대로 쓰긴 어렵다"는 글이 꽤 많았다. 우리는 일주일째 매일 밤 400~500번씩 부르고 있다. 둘 다 맞는 말이라고 생각한다. <b>무엇에 쓰느냐</b>에 따라 답이 갈린다.</p>
<h2 data-heading="TL;DR" data-ke-size="size26">TL;DR</h2>
<ul style="list-style-type: disc;" data-ke-list-type="disc">
<li><b>Strata</b>는 큰 MoE 모델을 작은 GPU&middot;통합 메모리에서 돌리는 로컬 추론 앱이다. 자주 쓰는 부분만 GPU에 두고, 나머지 전문가(expert)는 RAM이나 SSD에서 미리 끌어다 쓴다. OpenAI 호환 API를 연다.</li>
<li><b>Qwen4-35B-A3B</b>는 이름만 35B고 실제로는 57B급이다. 4비트로 줄여도 32GB에 통째로 안 올라간다. Strata의 <b>Compact 팩</b>(팩 11.5GB + 임베딩 표 11.5GB)은 메모리 안에 들어간다.</li>
<li><b>32GB에서 갈림길은 "메모리 안에 들어가느냐"다.</b> 들어가면 출력이 초당 60~73토큰으로 빠르다. 안 들어가서 SSD에서 끌어오기 시작하면 공식 문서 기준 초당 10~14토큰으로 떨어진다. "띄우기만 된다"는 경험은 대개 이쪽일 것으로 본다.</li>
<li><b>그래도 대화형 코딩 에이전트로는 비추천이다.</b> 입력 2만 토큰을 읽는 데 20~30초가 걸린다. 10만 토큰 문맥을 계속 주고받는 작업이면 매번 몇 분씩 기다린다. Compact는 품질도 일부 포기한 팩이다.</li>
<li><b>반대로 "입력은 짧고, 출력은 더 짧고, 사람이 기다리지 않는" 야간 배치에는 잘 맞는다.</b> 우리 배치는 묶음당 30초 안팎, 7일치 약 480묶음을 4시간쯤에 돈다.</li>
<li>벤치마크 여덟 번에서 건진 건 대부분 모델이 아니라 <b>출력 형식과 서버 검사</b> 이야기였다.</li>
</ul>
<h2 data-heading="1. Strata?" data-ke-size="size26">1. Strata?</h2>
<p data-ke-size="size16">Strata는 Windows&middot;Linux&middot;macOS에서 도는 로컬 AI 앱이자 추론 엔진이다.<br />데스크톱 앱, 터미널(strata launch), 소스 빌드 세 가지로 쓴다. 엔진은 MIT 라이선스다.</p>
<p data-ke-size="size16">핵심 아이디어는 <b>MoE 모델의 "전부를 한 번에 쓰지 않는" 성질을 메모리 배치에 이용하는 것</b>이다.</p>
<ul style="list-style-type: disc;" data-ke-list-type="disc">
<li>MoE(Mixture of Experts) 모델은 토큰마다 일부 전문가만 쓴다. Qwen4-35B-A3B의 A3B는 한 번에 활성화되는 파라미터가 3B라는 뜻이다.</li>
<li>Strata 팩은 "모든 토큰이 쓰는 부분", "전문가들", "다음에 쓸 전문가를 미리 맞히는 작은 가이드(약 0.16GiB)"로 나뉜다. 가이드가 맞힌 전문가를 RAM이나 SSD에서 미리 가져온다.</li>
<li>자주 쓰이는 전문가와 첫&middot;마지막 층은 더 높은 정밀도로 저장하고, 덜 쓰이는 전문가는 2비트 아래까지 줄인다(양자화를 고려한 학습).</li>
<li>큰 임베딩 표(PLE)는 GPU 메모리를 쓰지 않고 RAM에 따로 둔다. Q4판 11.52GB, Q8판 21.76GB.</li>
</ul>
<p data-ke-size="size16">Qwen4-35B-A3B용 팩은 세 가지다(모델 카드 수치).</p>
<p data-ke-size="size16">팩 크기 권장 GPU 전문가 평균 비트 원본과 같은 다음 단어 확신 단어가 바뀐 비율</p>
<table style="border-collapse: collapse; width: 100%;" border="1" data-ke-align="alignLeft">
<tbody>
<tr>
<td>Compact</td>
<td>11.49GB</td>
<td>12GB</td>
<td>2.13</td>
<td>89.3%</td>
<td>3.69%</td>
</tr>
<tr>
<td>Balanced</td>
<td>22.64GB</td>
<td>24GB</td>
<td>4.85</td>
<td>96.8%</td>
<td>0.13%</td>
</tr>
<tr>
<td>Ultra</td>
<td>28.08GB</td>
<td>32GB</td>
<td>6.21</td>
<td>97.6%</td>
<td>0.04%</td>
</tr>
</tbody>
</table>
<p data-ke-size="size16">&nbsp;</p>
<p data-ke-size="size16">품질은 원본(BF16)과 각 팩에 같은 36개 프롬프트를 160토큰씩 이어 쓰게 하고, 토큰마다 다음 단어가 원본과 같은지 비교한 값이다. "확신 단어"는 원본이 90% 이상 확신한 단어다. 모델 카드도 "36개 프롬프트로 모든 작업을 보여 주지는 못한다"고 적고 있다.</p>
<ul style="list-style-type: disc;" data-ke-list-type="disc">
<li><b>지원 하드웨어</b>: NVIDIA RTX 20~50 시리즈, AMD RX 7000&middot;9000 일부, Intel Arc(Linux), Apple Silicon M1 이상(macOS 15 이상, Intel 맥 불가).</li>
<li><b>API</b>: OpenAI 호환(http://127.0.0.1:8080/v1)과 Anthropic 형식(/v1/messages)을 같은 서버에서 연다. 브라우저 채팅 화면도 있다.</li>
<li><b>프로젝트 규모</b>: GitHub 별 6.5만, 이슈 탭 1.6천 건(2026-12 기준). 릴리스가 아주 잦다. 우리가 12-08에 0.2.29를 깔았는데 12-16에 벌써 0.2.33이 나왔다.</li>
</ul>
<h2 data-heading="2. 좋은점" data-ke-size="size26">2. 좋은점</h2>
<ul style="list-style-type: disc;" data-ke-list-type="disc">
<li><b>메모리보다 큰 모델을 일단 띄운다.</b> 일반 4비트 양자화로는 32GB에 못 올리는 모델을 Compact 팩으로 메모리 안에 넣었다. 메모리를 넘는 팩도 SSD에서 끌어와 "돌긴 돈다".</li>
<li><b>들어가기만 하면 빠르다.</b> 우리 M6 32GB 실측은 출력 초당 60~73토큰, 입력 초당 600~1,050토큰이었다. 사전 조사 때 본 M4 32GB 공개 수치(이전 모델, SSD 스트리밍)는 출력 초당 14토큰이었다.</li>
<li><b>OpenAI 호환 API라 붙이기 쉽다.</b> 우리 코드는 chat/completions 한 군데만 부른다. 나중에 Bedrock 같은 클라우드 모델로 바꿔도 주소와 모델 이름만 바뀐다.</li>
<li><b>설치가 홈 폴더 안에서 끝난다.</b> sudo가 필요 없고, 설치 스크립트를 읽어 봤을 때 텔레메트리 호출은 없었다.</li>
<li><b>팩 선택이 정직하다.</b> 크기와 품질을 표로 보여 주고, Compact가 무엇을 포기했는지 숨기지 않는다.</li>
</ul>
<h2 data-heading="3. 단점과 주의할 점" data-ke-size="size26">3. 단점과 주의할 점</h2>
<h3 data-heading="&quot;32GB에서는 띄우기만 된다&quot;는 말에 대해" data-ke-size="size23">"32GB에서는 띄우기만 된다"는 말에 대해</h3>
<p data-ke-size="size16">공식 Mac 문서를 보면 이 말이 어디서 나오는지 짐작이 간다.</p>
<ul style="list-style-type: disc;" data-ke-list-type="disc">
<li>문서에 실린 32GB 측정(M4 맥미니)은 모두 <b>SSD 스트리밍</b> 상태다. 이전 세대 모델 기준으로 출력 초당 9~14토큰이다. 이 속도면 1,000토큰 답 하나에 1~2분이 걸린다. 대화형으로 쓰면 "띄우기만 된다"는 느낌이 맞다.</li>
<li>엔진은 "가중치 + 12GiB(프롬프트 버퍼&middot;대화 메모리&middot;macOS 몫)"가 Metal이 쓸 수 있는 메모리(전체의 약 3/4)에 안 들어가면 스트리밍으로 바꾼다. 32GB면 Metal 몫이 약 24GB라, <b>Balanced(22.6GB)나 Ultra는 거의 확실히 스트리밍</b>이다.</li>
<li>Compact(11.5GB)는 이 선 안쪽이다. 우리가 빠르게 쓰는 건 Compact라서다.</li>
</ul>
<p data-ke-size="size16">즉 32GB에서 "쓸 만하다"는 건 <b>Compact를 쓰고, 다른 큰 프로세스를 함께 띄우지 않을 때</b> 이야기다.</p>
<p data-ke-size="size16">실제로 처음엔 같은 맥미니에서 다른 리소스(브라우저 최대 7개)가 돌고 있었고, 그 상태로 쟀다면 스왑 때문에 틀린 결론을 냈을 것이다. 크롤러를 내린 뒤 여유 메모리 최저가 26~28%였다.</p>
<h3 data-heading="그 밖의 단점" data-ke-size="size23">그 밖의 단점</h3>
<ul style="list-style-type: disc;" data-ke-list-type="disc">
<li><b>Compact는 품질을 포기한 팩이다.</b> 확신 단어가 바뀐 비율이 3.69%다(Balanced 0.13%). 우리 배치에서는 판단 문장 10.4%에 한자나 깨진 글자가 섞였다(「한时间段에」, 「午后 한 블록」). 팩 탓인지 모델 자체의 성향인지는 가려 보지 못했다. 서버가 그런 문장을 버리게 해서 막았다.</li>
<li><b>문맥 창이 짧게 측정돼 있다.</b> 문서는 32K까지 측정했고, 96GB 미만이면 32K를 권한다. 우리는 48K로 쓰는데, 이건 측정 범위 밖이다.</li>
<li><b>JSON 모드나 스키마 강제가 없다.</b> 괄호를 빠뜨리거나 답이 잘려 오는 걸 받는 쪽에서 처리해야 한다.</li>
<li><b>Mac에서 동시 요청은 기대하지 않는 게 좋다.</b> 최신 릴리스 노트에도 Mac의 새 디코딩 방식은 "한 번에 한 요청"이라고 적혀 있다. 여러 사람이 동시에 쓰는 서버로는 맞지 않는다.</li>
<li><b>Mac 문서와 실제가 어긋난다.</b> Mac 문서에는 Qwen4 이야기가 없고, Qwen4의 Mac 지원 상황은 릴리스 노트에서만 확인된다. 우리가 깐 0.2.29의 릴리스 노트는 새 Qwen4 엔진이 NVIDIA용이고 Mac은 나중이라고 했는데, 실제로는 Mac 엔진이 깔리고 떴다. 직접 띄워 봐야 안다.</li>
<li><b>릴리스가 너무 잦다.</b> 8일에 5번 나왔다. 운영에 쓰려면 버전을 고정해야 한다.</li>
<li><b>서비스로 띄우는 방법이 문서에 없다.</b> launchd 등록은 직접 감쌌다.</li>
<li><b>첫 요청이 느리다.</b> 로드 뒤 첫 요청은 커널 컴파일이나 데이터 적재로 느리다. 우리 첫 시험에서 입력 읽기가 첫 요청 초당 5.9토큰, 두 번째 요청 301토큰이었다.</li>
</ul>
<h2 data-heading="4. 그래도 쓴다면? 어떤 일에 맞을까" data-ke-size="size26">4. 그래도 쓴다면? 어떤 일에 맞을까</h2>
<p data-ke-size="size16"><b>맞는 일</b></p>
<ul style="list-style-type: disc;" data-ke-list-type="disc">
<li><b>사람이 기다리지 않는 배치.</b> 밤새 돌고 아침에 결과만 있으면 되는 일. 묶음당 30초든 1분이든 상관없다.</li>
<li><b>입력이 수천~수만 토큰, 출력이 수백~수천 토큰인 일.</b> 분류, 라벨 붙이기, 짧은 판단처럼 출력이 짧은 일. 로컬 모델은 출력이 느리니까 출력이 짧을수록 유리하다.</li>
<li><b>데이터가 밖으로 나가면 안 되는 일.</b> 이게 우리가 로컬을 고른 이유다.</li>
<li><b>장비가 밤에 놀고 있을 때.</b> 우리 워커는 일이 있을 때만 Strata를 띄우고 끝나면 내려서, 낮에는 같은 맥미니를 다른 일에 쓴다.</li>
</ul>
<p data-ke-size="size16"><b>안 맞는 일</b></p>
<ul style="list-style-type: disc;" data-ke-list-type="disc">
<li>Claude Code처럼 10만 토큰 문맥을 계속 다시 읽는 대화형 코딩 에이전트</li>
<li>여러 사람이 동시에 부르는 채팅 서버</li>
<li>품질이 최우선인 일(그럼 Balanced 이상, 즉 더 큰 메모리가 필요하다)</li>
</ul>
<h2 data-heading="5. 설치 &mdash; 명령과 함정" data-ke-size="size26">5. 설치 &mdash; 명령과 함정</h2>
<pre class="jboss-cli"><code># 설치 (홈 폴더, sudo 없음). 버전을 고정해서 받는다
curl -fsSL https://github.com/Niko1221/Strata/releases/download/v0.2.29/install.sh -o strata-install.sh
STRATA_FEED=https://github.com/Niko1221/Strata/releases/download/v0.2.29 sh strata-install.sh
~/.local/bin/strata --version
<h1>모델 계열 이름 찾기: qwen4 / qwen4-35b 가 아니라 qwen4-35b-a3b</h1>
<p>strata launch --family qwen4-35b-a3b --model compact --plan --output json --yes</p>
<h1>Compact 팩과 임베딩 표 받기 (오래 걸리니 nohup)</h1>
<p>nohup ~/.local/bin/strata install --family qwen4-35b-a3b --model Compact --yes <br>
&gt; ~/strata-logs/install-compact.log 2&gt;&amp;1 &amp;
</code></pre></p>
<h3 data-heading="함정: 설치가 모델을 자동으로 띄워 둔다" data-ke-size="size23">함정: 설치가 모델을 자동으로 띄워 둔다</h3>
<p data-ke-size="size16">다음 날 아침에 보니, <b>설치 프로그램이 다운로드를 마치고 모델을 기본 설정(문맥 128K, 이미지 켬, 사고 과정 high)으로 띄워 둔 채였다.</b> 밤새 약 15시간 크롤러와 함께 메모리를 먹고 있었다.</p>
<ul style="list-style-type: disc;" data-ke-list-type="disc">
<li>이렇게 뜬 모델은 strata launch --stop이 찾지 못한다. 프로세스를 직접 종료해야 했다.</li>
<li>설치 뒤에는 pgrep -fl strata와 8080 포트로 떠 있는 게 없는지 꼭 본다.</li>
</ul>
<h3 data-heading="실제로 쓰는 실행 옵션" data-ke-size="size23">실제로 쓰는 실행 옵션</h3>
<pre class="dsconfig"><code>strata launch --family qwen4-35b-a3b --model compact --context 48k \
  --vision off --thinking off --ple q4 --no-tui --yes
# 내리기
strata launch --stop
</code></pre>
<p data-ke-size="size16">&nbsp;</p>
<p data-ke-size="size16">옵션 이유</p>
<table style="border-collapse: collapse; width: 100%;" border="1" data-ke-align="alignLeft">
<tbody>
<tr>
<td>--context 48k</td>
<td>입력+출력이 이 안에 들어가야 한다. 처음엔 32K였다</td>
</tr>
<tr>
<td>--vision off</td>
<td>이미지를 안 쓴다. 기본은 켜져 있다</td>
</tr>
<tr>
<td>--thinking off</td>
<td>사고 과정이 기본으로 켜져 있다. 켜 두면 출력 토큰을 다 먹는다</td>
</tr>
<tr>
<td>--ple q4</td>
<td>임베딩 표를 4비트로 RAM에 둔다</td>
</tr>
</tbody>
</table>
<p data-ke-size="size16">&nbsp;</p>
<p data-ke-size="size16">요청은 temperature: 0, max_tokens: 12000, 사고 과정 끔으로 보낸다.</p>
<h3 data-heading="상시 운영: launchd + caffeinate" data-ke-size="size23">상시 운영: launchd + caffeinate</h3>
<p data-ke-size="size16">워커(Node 스크립트 파일 하나)를 LaunchAgent로 등록했다.</p>
<ul style="list-style-type: disc;" data-ke-list-type="disc">
<li>/usr/bin/caffeinate -i node worker.ts 형태로 띄워 워커가 도는 동안 잠들지 않게 한다.</li>
<li>KeepAlive, ThrottleInterval 60.</li>
<li>LaunchAgent라 그 계정이 로그인돼 있어야 돈다. 자동 로그인과 sudo pmset -a autorestart 1(정전 뒤 다시 켜짐)을 켠다.</li>
<li>워커는 15분마다 서버에 "일 있어?"라고 묻고, 일이 있을 때만 Strata를 띄운다. 일이 없어지면 내린다.</li>
</ul>
<p data-ke-size="size16">워커가 서버에서 일을 <b>가져가는(pull)</b> 구조로 만든 이유도 남겨 둔다.</p>
<ul style="list-style-type: disc;" data-ke-list-type="disc">
<li>맥미니에 운영 DB 자격증명을 두지 않는다. 워커는 전용 토큰 하나만 갖는다.</li>
<li>프롬프트 만들기, 답 읽기, 검사, 저장은 전부 서버가 한다. 워커는 메시지를 Strata에 전달만 한다. 그래서 고칠 일이 생기면 서버만 배포하면 됐다. 실제로 아래 수정은 전부 서버 배포였다.</li>
<li>맥미니가 사내망 안에 있어도 된다. 서버가 맥미니로 들어올 필요가 없다.</li>
</ul>
<h2 data-heading="6. 벤치마크 여덟 번에서 건진 일반론" data-ke-size="size26">6. 벤치마크 여덟 번에서 건진 일반론</h2>
<p data-ke-size="size16">꾸민 데이터로 네 번, 실데이터로 네 번 돌렸다. 숫자보다 거기서 나온 규칙이 더 오래 쓸 만해서 그쪽 위주로 적는다.</p>
<h3 data-heading="① 로컬 모델의 병목은 출력 토큰이다" data-ke-size="size23">① 로컬 모델의 병목은 출력 토큰이다</h3>
<p data-ke-size="size16">입력은 초당 1,000토큰 가까이 읽는데 출력은 초당 60~70토큰이다. 출력 1,000토큰을 줄이면 15초가 준다.</p>
<p data-ke-size="size16">첫 측정에서 답이 매번 출력 상한(8,000토큰)에 걸려 JSON이 잘렸다. 모델이 항목마다 이메일, 36자 UUID, 원문 문장을 되풀이하고 있었다. 항목 하나에 약 95토큰이었다.</p>
<p data-ke-size="size16">&rarr; <b>긴 값은 넘기지 말고 짧은 참조 번호(p1, r1, t1)로 주고받고, 원래 값으로 되돌리는 건 서버가 한다.</b> 출력이 약 7,000 &rarr; 3,000토큰으로 줄었다. 덤으로 개인정보를 모델에 덜 넘기게 됐다.</p>
<h3 data-heading="② 프롬프트로 부탁한 개수&middot;범위 규칙은 안 지켜진다. 구조와 코드로 강제한다" data-ke-size="size23">② 프롬프트로 부탁한 개수&middot;범위 규칙은 안 지켜진다. 구조와 코드로 강제한다</h3>
<ul style="list-style-type: disc;" data-ke-list-type="disc">
<li>"사람당 최대 3건"이라고 했더니 10명에 판단이 99~110건 나왔다. 출력 구조를 { "person": "p1", "items": [최대 3건] }처럼 사람별로 묶고, 서버도 앞의 3건만 남기게 했다. 20건 안팎으로 줄었다.</li>
<li>"「한 일」 줄만 골라"라고 했더니 실데이터에서 매칭의 41%가 한 일이 아닌 줄(제목, 업무 기록 블록, 대기 항목 등)이었다. 서버가 매칭할 줄 번호를 정해서 넘기고, 범위 밖 답을 버리게 하자 0이 됐다.</li>
<li>"한국어로만"은 10.4%가 어겼다. 서버가 한자&middot;깨진 글자가 섞인 문장을 버리게 하자 0이 됐다.</li>
</ul>
<p data-ke-size="size16">전에 프롬프트로 "기존 것과 겹치지 않게 골라"라고만 부탁한 자동화가 한 주제로 쏠린 적이 있다. 같은 교훈을 또 배웠다. <b>결정적이어야 하는 제약은 코드에 둔다.</b></p>
<h3 data-heading="③ 잘린 답은 고치지 않는다" data-ke-size="size23">③ 잘린 답은 고치지 않는다</h3>
<p data-ke-size="size16">jsonrepair로 괄호 하나 빠진 답 같은 <b>끝까지 쓴 답의 작은 실수</b>만 고쳐 읽는다. finish_reason=length인 답을 고쳐 읽으면 중간에 끊긴 문장이 결과로 저장된다. 그런 답은 실패로 남기고 다시 돌린다.</p>
<h3 data-heading="④ 문맥 창은 입력+출력이다" data-ke-size="size23">④ 문맥 창은 입력+출력이다</h3>
<p data-ke-size="size16">finish_reason=length인데 출력이 500~1,400토큰밖에 안 되는 경우가 있었다. 출력 상한이 아니라 <b>입력+출력이 문맥 창(48K)을 넘은 것</b>으로 본다. 묶음을 나누는 기준은 입력 토큰 수로 잡고, 가장 큰 묶음이 문맥 창의 몇 %인지 늘 본다. 첫 실데이터에서 가장 큰 묶음이 입력 4만 2천 토큰이었고, 그래서 큰 묶음을 나눴다.</p>
<h3 data-heading="⑤ 버린 것을 세야 원인이 보인다" data-ke-size="size23">⑤ 버린 것을 세야 원인이 보인다</h3>
<p data-ke-size="size16">판단 6건이 버려진 적이 있는데, 버린 수를 기록해 둔 덕에 원인을 찾았다. 모델은 held: true를 맞게 인용했는데, <b>서버 검사가 숫자만 받아서</b> 버린 것이었다. 모델 탓으로 돌렸으면 프롬프트만 계속 고쳤을 것이다.</p>
<h3 data-heading="⑥ temperature 0이면 검사만 다시 돌려 볼 수 있다" data-ke-size="size23">⑥ temperature 0이면 검사만 다시 돌려 볼 수 있다</h3>
<p data-ke-size="size16">같은 입력에 세 번 모두 같은 답이 나왔다. 그래서 서버 검사를 고친 뒤 모델을 다시 부르지 않고 <b>저장해 둔 같은 답으로 검사만 다시 돌려</b> 확인할 수 있었다.</p>
<h3 data-heading="⑦ 실패한 일을 바로 다시 내주면 핫루프가 된다" data-ke-size="size23">⑦ 실패한 일을 바로 다시 내주면 핫루프가 된다</h3>
<p data-ke-size="size16">워커를 처음 켰을 때 한 묶음이 4초마다 17번 실패를 되풀이했다. 서버가 실패한 일을 쉬지 않고 바로 다시 내줬기 때문이다. 같은 입력으로 3번 연속 실패하면 6시간 쉬게 했다. 실패 기록에는 원문 대신 모양 정보(최상위 키 이름)만 남긴다.</p>
<h3 data-heading="⑧ 모델보다 배관이 느릴 수 있다" data-ke-size="size23">⑧ 모델보다 배관이 느릴 수 있다</h3>
<p data-ke-size="size16">모델 처리는 묶음당 2~7초인데 묶음 사이가 20초 넘게 비었다. 서버가 일 하나를 내줄 때마다 7일치 데이터를 전부 다시 훑고 있었다. 고치고 나니 묶음 사이 빈 시간 중앙값이 0.5초가 됐다. <b>"모델 시간"과 "일 하나 전체(받기~올리기)"를 따로 재야</b> 이런 게 보인다.</p>
<h3 data-heading="⑨ 공개 벤치마크는 참고만, 내 입력 크기로 잰다" data-ke-size="size23">⑨ 공개 벤치마크는 참고만, 내 입력 크기로 잰다</h3>
<p data-ke-size="size16">공개 수치로 7시간을 걱정했는데 실제로는 그보다 훨씬 빨랐다. 반대로 짧은 요청 두 건으로 잰 숫자는 2만 토큰 입력에서 맞지 않았다. <b>실제 크기의 입력으로, 메모리를 함께 쓰는 프로세스를 내린 상태에서</b> 재야 한다. 기록할 것은 모델 시작 시간, prefill&middot;decode 속도, 여유 메모리 최저, 스왑, 출력 토큰, finish_reason, JSON이 바로 읽혔는지, 검사를 통과하거나 버려진 수다.</p>
<h3 data-heading="지금 숫자" data-ke-size="size23">지금 숫자</h3>
<p data-ke-size="size16">항목 값</p>
<table style="border-collapse: collapse; width: 100%;" border="1" data-ke-align="alignLeft">
<tbody>
<tr>
<td>장비</td>
<td>Apple M6, 32GB</td>
</tr>
<tr>
<td>모델</td>
<td>Qwen4-35B-A3B Strata Compact, 문맥 48K</td>
</tr>
<tr>
<td>출력 / 입력 속도</td>
<td>초당 60~73 / 600~1,050토큰</td>
</tr>
<tr>
<td>묶음 하나 (입력 평균 약 9,600, 출력 약 1,000토큰)</td>
<td>평균 약 28초</td>
</tr>
<tr>
<td>7일치 약 480묶음</td>
<td>약 4시간</td>
</tr>
<tr>
<td>실패</td>
<td>480묶음 중 8~13묶음 (대부분 문맥 초과&middot;JSON 모양 오류)</td>
</tr>
<tr>
<td>여유 메모리 최저</td>
<td>26~28%</td>
</tr>
</tbody>
</table>
<h2 data-heading="7. 마무리" data-ke-size="size26">7. 마무리</h2>
<p data-ke-size="size16">"32GB에서 Strata는 쓸 만한가"에 대한 내 답은 이렇다. <b>대화 상대로는 아니고, 밤에 도는 일꾼으로는 그렇다.</b> 그리고 쓸 만하게 만든 건 대부분 모델 바깥, 즉 출력 형식을 줄이고 서버가 검사하고 버리게 한 부분이었다.</p>
<p data-ke-size="size16">이번 작업은 솔직히 클로드 코드가 "다음은 이걸 재 보자"고 하면 따라가면서 했다. 그래서 숫자와 과정을 최대한 남겨 뒀다. 다음에 다른 모델이나 다른 장비로 옮길 때 이 체크리스트부터 다시 꺼내 볼 생각이다.</p>