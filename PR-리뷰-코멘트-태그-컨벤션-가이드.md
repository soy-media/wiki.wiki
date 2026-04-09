<html>
<body>
<!--StartFragment--><html><head></head><body><h1>PR 리뷰 코멘트 태그 컨벤션 가이드</h1>
<h2>개요</h2>
<p>PR 리뷰 시 코멘트 앞에 <strong>태그(라벨)</strong> 를 붙여 의도를 명확히 전달하는 방식이다.
<a href="https://conventionalcomments.org/">Conventional Comments</a> 표준을 기반으로 하며, 팀 상황에 맞게 변형하여 사용할 수 있다.</p>
<h2>코멘트 형식</h2>
<pre><code>&lt;label&gt; [(decoration)]: &lt;subject&gt;

[discussion]
</code></pre>
<ul>
<li><strong>label</strong> (필수): 코멘트의 종류</li>
<li><strong>decoration</strong> (선택): 부가 정보 (blocking, non-blocking, if-minor 등)</li>
<li><strong>subject</strong> (필수): 핵심 내용 요약</li>
<li><strong>discussion</strong> (선택): 배경, 이유, 다음 단계 등 보충 설명</li>
</ul>
<h2>주요 태그 (Labels)</h2>
<h3><code>praise</code> — 칭찬</h3>
<p>좋은 코드나 개선된 부분을 인정할 때 사용한다.</p>
<blockquote>
<p><strong>praise:</strong> 이 부분 헬퍼 함수로 분리한 거 깔끔하네요!</p>
</blockquote>
<h3><code>suggestion</code> — 제안</h3>
<p>개선 아이디어나 더 나은 패턴을 제안할 때 사용한다.</p>
<blockquote>
<p><strong>suggestion (non-blocking):</strong> <code>Optional</code>을 사용하면 null 체크를 줄일 수 있을 것 같습니다.</p>
</blockquote>
<h3><code>issue</code> — 문제점</h3>
<p>버그, 논리 오류 등 반드시 수정이 필요한 문제를 지적할 때 사용한다.</p>
<blockquote>
<p><strong>issue (blocking):</strong> 이 로직은 배열이 비어있을 때 <code>IndexOutOfBoundsException</code>이 발생합니다.</p>
</blockquote>
<h3><code>question</code> — 질문</h3>
<p>코드의 의도나 맥락이 궁금할 때 사용한다.</p>
<blockquote>
<p><strong>question:</strong> 여기서 캐시 TTL을 5분으로 설정한 이유가 있나요?</p>
</blockquote>
<h3><code>thought</code> — 생각/의견</h3>
<p>깊이 고민할 필요까지는 없지만 공유하고 싶은 생각이 있을 때 사용한다.</p>
<blockquote>
<p><strong>thought:</strong> 나중에 이 모듈을 분리하면 테스트가 더 수월해질 것 같습니다.</p>
</blockquote>
<h3><code>nitpick</code> — 사소한 지적</h3>
<p>기능에는 영향이 없지만 스타일이나 컨벤션 차원에서 짚어주고 싶을 때 사용한다.</p>
<blockquote>
<p><strong>nitpick (non-blocking):</strong> 변수명 <code>uc</code>보다 <code>userCount</code>가 더 명확할 것 같습니다.</p>
</blockquote>
<h3><code>todo</code> — 할 일</h3>
<p>이 PR 또는 후속 작업에서 처리해야 할 사항을 남길 때 사용한다.</p>
<blockquote>
<p><strong>todo:</strong> 이 엔드포인트에 대한 통합 테스트를 추가해주세요.</p>
</blockquote>
<h3><code>chore</code> — 잡일</h3>
<p>리팩터링, 정리, 설정 변경 등 기능과 직접 관련 없는 작업을 요청할 때 사용한다.</p>
<blockquote>
<p><strong>chore:</strong> 사용하지 않는 import 정리가 필요합니다.</p>
</blockquote>
<h3><code>note</code> — 참고</h3>
<p>리뷰어가 참고 정보를 공유할 때 사용한다. 수정 요청은 아니다.</p>
<blockquote>
<p><strong>note:</strong> 이 라이브러리는 다음 메이저 버전에서 deprecated될 예정입니다.</p>
</blockquote>
<h2>데코레이션 (Decorations)</h2>
<p>태그 뒤에 괄호로 붙여 코멘트의 중요도와 맥락을 추가한다.</p>

데코레이션 | 의미
-- | --
blocking | 이 코멘트가 해결되기 전까지 머지 불가
non-blocking | 참고 사항이며 머지를 막지 않음
if-minor | 수정이 간단하면 반영, 아니면 넘어가도 됨


<p>커스텀 데코레이션도 가능하다: <code>security</code>, <code>performance</code>, <code>test</code>, <code>a11y</code> 등</p>
<h3>예시</h3>
<pre><code>suggestion (blocking, security): 직접 DOM purify 함수를 구현하기보다
기존 라이브러리 사용을 권장합니다.
</code></pre>
<pre><code>suggestion (non-blocking, test): 고양이가 완전히 사라지는 케이스에 대한
단위 테스트가 빠진 것 같습니다.
</code></pre>
<h2>PR 승인/반려 기준 (권장)</h2>
<ul>
<li><strong>Approve</strong> — <code>praise</code>, <code>suggestion (non-blocking)</code>, <code>nitpick</code>, <code>thought</code>, <code>note</code>만 있는 경우</li>
<li><strong>Comment</strong> — <code>question</code>이 있거나 논의가 필요한 경우</li>
<li><strong>Request Changes</strong> — <code>issue (blocking)</code> 또는 <code>todo (blocking)</code>가 있는 경우</li>
</ul>
<h2>참고 자료</h2>
<ul>
<li><a href="https://conventionalcomments.org/">Conventional Comments 공식 사이트</a></li>
<li><a href="https://graphite.com/guides/conventional-comments">Graphite — Conventional Comments 가이드</a></li>
</ul></body></html><!--EndFragment-->
</body>
</html>