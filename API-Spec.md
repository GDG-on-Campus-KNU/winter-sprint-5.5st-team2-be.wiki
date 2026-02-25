<html>
<body>
<!--StartFragment--><h1 data-start="97" data-end="119">📘 API Specification</h1>
<hr data-start="121" data-end="124">
<h1 data-start="126" data-end="156">🟢 1. Common Response Format</h1>
<p data-start="158" data-end="199">모든 API 응답은 아래와 같은 <strong data-start="176" data-end="192">일관된 공통 응답 형식</strong>을 따릅니다.</p>
<pre class="overflow-visible! px-0!" data-start="201" data-end="288"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border corner-superellipse/1.1 border-token-border-light bg-token-bg-elevated-secondary rounded-3xl"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="pointer-events-none absolute inset-x-px top-6 bottom-6"><div class="sticky z-1!"><div class="bg-token-bg-elevated-secondary sticky"></div></div></div><div class="corner-superellipse/1.1 rounded-3xl bg-token-bg-elevated-secondary"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>{</span><br><span>  "status": </span><span class="ͼc">"SUCCESS"</span><span>,</span><br><span>  "message": </span><span class="ͼc">"요청이 성공적으로 처리되었습니다."</span><span>,</span><br><span>  "data": { }</span><br><span>}</span></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h3 data-start="290" data-end="312">🔹 Response Fields</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
필드 | 타입 | 설명
-- | -- | --
status | String | SUCCESS / FAIL
message | String | 응답 메시지
data | Object | 실제 응답 데이터

</div></div>
<hr data-start="3492" data-end="3495">
<h3 data-start="3497" data-end="3517">❗ Error Response</h3>
<p data-start="3519" data-end="3542">비즈니스 로직 오류 또는 잘못된 요청 시:</p>
<ul data-start="3544" data-end="3620">
<li data-start="3544" data-end="3563">
<p data-start="3546" data-end="3563">400 Bad Request</p>
</li>
<li data-start="3564" data-end="3584">
<p data-start="3566" data-end="3584">401 Unauthorized</p>
</li>
<li data-start="3585" data-end="3602">
<p data-start="3587" data-end="3602">403 Forbidden</p>
</li>
<li data-start="3603" data-end="3620">
<p data-start="3605" data-end="3620">404 Not Found</p>
</li>
</ul>
<p data-start="3622" data-end="3657">적절한 HTTP 상태 코드와 함께 에러 상세 정보를 반환합니다.</p><!--EndFragment-->
</body>
</html>