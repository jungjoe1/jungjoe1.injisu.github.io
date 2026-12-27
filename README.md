# jungjoe1.injisu.github.io
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>랜덤 포레스트 서술형 자동 채점</title>
<style>
:root{--ink:#172033;--muted:#667085;--line:#e6eaf0;--bg:#f5f7fb;--blue:#315efb;--green:#16834a;--red:#d43838}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font-family:system-ui,-apple-system,"Noto Sans KR",sans-serif}
main{max-width:1080px;margin:0 auto;padding:34px 20px 60px}
.hero{background:#fff;border:1px solid var(--line);border-radius:22px;padding:30px;box-shadow:0 8px 28px #15284a0a}
.kicker{font-size:12px;font-weight:800;letter-spacing:.08em;color:var(--blue)}
h1{font-size:clamp(25px,4vw,36px);margin:10px 0 12px;letter-spacing:-.04em}
.question{font-weight:750;font-size:18px;line-height:1.55;margin:18px 0 8px}
.sub{color:var(--muted);line-height:1.7;font-size:14px}
.actions{display:flex;gap:12px;align-items:center;flex-wrap:wrap;margin-top:22px}
button{border:0;background:var(--blue);color:white;border-radius:12px;padding:14px 22px;font-size:15px;font-weight:800;cursor:pointer}
button:disabled{opacity:.65;cursor:wait}.meta{font-size:13px;color:var(--muted)}
.stats{display:none;grid-template-columns:repeat(3,1fr);gap:12px;margin:18px 0}
.stat{background:#fff;border:1px solid var(--line);border-radius:16px;padding:17px}
.stat small{color:var(--muted);display:block;margin-bottom:7px}.stat strong{font-size:25px}
.section{display:none;margin-top:26px}.section h2{font-size:20px;letter-spacing:-.03em}
.legend{display:flex;gap:16px;flex-wrap:wrap;color:var(--muted);font-size:13px;margin:10px 0 16px}
.dot{display:inline-block;width:9px;height:9px;border-radius:50%;margin-right:6px}.green{background:var(--green)}.red{background:var(--red)}
.results{display:grid;gap:11px}
.card{background:#fff;border:1px solid var(--line);border-radius:16px;padding:17px 18px;display:grid;grid-template-columns:1fr auto;gap:14px;align-items:center}
.card.match{border-left:5px solid #20a05b}.card.miss{border-left:5px solid #e04b4b}
.student{font-size:13px;font-weight:850;color:var(--muted);margin-bottom:7px}
.answer{font-size:14px;line-height:1.65;overflow-wrap:anywhere}
.scores{display:flex;gap:9px;align-items:center;white-space:nowrap}
.score{border-radius:10px;padding:9px 11px;text-align:center;min-width:68px;background:#f1f4f8}
.score b{font-size:20px;display:block}.score small{font-size:11px;color:var(--muted)}
.pred{background:#e9f7ef;color:#116b3c}.miss .pred{background:#fff0f0;color:#b42323}
.note{margin-top:22px;background:#eef3ff;border:1px solid #dce6ff;border-radius:14px;padding:16px;font-size:13px;line-height:1.7;color:#34456f}
@media(max-width:650px){main{padding:18px 12px 40px}.hero{padding:22px}.stats{grid-template-columns:1fr}.card{grid-template-columns:1fr}.scores{justify-content:flex-start}.score{min-width:74px}}
</style>
</head>
<body>
<main>
 <section class="hero">
  <div class="kicker">AI MATHEMATICS · TEXT DATA · RANDOM FOREST</div>
  <h1>수학 서술형 답안 자동 채점</h1>
  <div class="question">질문: “지도학습과 비지도학습이 무엇인지 정확히 서술하시오.”</div>
  <p class="sub">업로드한 TF-IDF 전처리 데이터의 34개 답안을 랜덤 포레스트 분류 모델로 예측하고, 각 답안의 실제 총점과 비교합니다.</p>
  <div class="actions">
   <button id="gradeBtn" onclick="runGrading()">채점하기</button>
   <span class="meta">총 34개 답안 · 점수 범위 0~3점 · 랜덤 포레스트</span>
  </div>
 </section>
 <section class="stats" id="stats">
  <div class="stat"><small>예측 정확도</small><strong id="accuracy">-</strong></div>
  <div class="stat"><small>실제 점수와 일치</small><strong id="correct">-</strong></div>
  <div class="stat"><small>비교한 답안 수</small><strong id="total">-</strong></div>
 </section>
 <section class="section" id="resultSection">
  <h2>학생별 채점 결과</h2>
  <div class="legend"><span><i class="dot green"></i>예측 점수 = 실제 총점</span><span><i class="dot red"></i>예측 점수 ≠ 실제 총점</span></div>
  <div class="results" id="results"></div>
 </section>
 <div class="note" id="methodNote" style="display:none">
  <b>모델 및 평가 방법</b><br>
  입력값은 파일에 들어 있는 TF-IDF 특징 25개이며, 정답 라벨은 교사가 부여한 ‘총점’(0~3점)입니다. 랜덤 포레스트는 부트스트랩 표본과 무작위 특징 선택을 이용해 여러 결정나무를 학습하고, 다수결로 점수를 예측합니다.<br>
  공정한 비교를 위해 각 학생의 점수를 예측할 때 해당 학생의 답안은 학습에서 제외하는 Leave-One-Out 방식으로 평가했습니다. 데이터가 34개로 적으므로 결과는 이 데이터셋에 대한 시범 결과이며, 실제 채점 성능을 일반화해 보장하지는 않습니다.
 </div>
</main>
<script>
const DATA = [{"id":"학생_01","answer":"지도학습은 정답이 있는 데이터를 이용해 학습하는 반면, 비지도학습은 정답이 없는 데이터에서 패턴이나 구조를 스스로 찾는다.","actual":3,"x":[0.3070034929020308,0.2785567950474499,0.0,0.0,0.0,0.1072343527089746,0.2248356224006956,0.0,0.0,0.0,0.3070034929020308,0.2248356224006956,0.2347682261219704,0.0,0.0,0.2347682261219704,0.288003132424292,0.2959357671768536,0.2580227879401557,0.2719385565391902,0.1168608961187501,0.2457482101283681,0.288003132424292,0.2074263380368836,0.0]},{"id":"학생_02","answer":"지도학습은 입력 데이터와 정답을 함께 사용하지만, 비지도학습은 입력 데이터만 사용하여 학습한다.","actual":3,"x":[0.0,0.2542304072520965,0.3014165916703037,0.0,0.0,0.0978695678774365,0.0,0.0,0.2801928526460978,0.0,0.0,0.0,0.0,0.6028331833406074,0.6028331833406074,0.0,0.0,0.1350458361588653,0.0,0.0,0.1066554244604013,0.0,0.0,0.0,0.0]},{"id":"학생_03","answer":"지도학습은 주어진 정답을 바탕으로 예측하는 방법이고, 비지도학습은 데이터의 숨겨진 특징이나 군집을 발견하는 방법이다.","actual":3,"x":[0.0,0.3818722544290434,0.0,0.0,0.7074445533306064,0.2940141813036001,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.405697008966388,0.0,0.0,0.3204081512200318,0.0,0.0,0.0,0.0]},{"id":"학생_04","answer":"지도학습은 레이블이 있는 데이터를 학습하여 새로운 데이터의 값을 예측하고, 비지도학습은 레이블 없이 데이터의 특성을 분석한다.","actual":3,"x":[0.0,0.5990527441507588,0.0,0.0,0.0,0.1537425147514328,0.0,0.0,0.0,0.0,0.0,0.3223481386361141,0.3365885703220549,0.0,0.0,0.3365885703220549,0.4129117649021332,0.0,0.0,0.0,0.1675441459898788,0.0,0.0,0.297388346456651,0.0]},{"id":"학생_05","answer":"지도학습은 정답을 알고 있는 상태에서 학습하지만, 비지도학습은 정답 없이 데이터 간의 관계나 패턴을 찾아 학습한다.","actual":3,"x":[0.0,0.187228493610173,0.0,0.0,0.0,0.1441524793358087,0.3022409479174059,0.0,0.0,0.0,0.0,0.3022409479174059,0.3155931006232433,0.0,0.0,0.3155931006232433,0.0,0.3978191081962653,0.3468536310155592,0.0,0.1570932027597566,0.3303532206557231,0.3871554641460183,0.0,0.0]},{"id":"학생_06","answer":"지도학습은 분류나 회귀와 같이 정답을 예측하는 데 사용되고, 비지도학습은 군집화나 차원 축소와 같이 데이터의 구조를 파악하는 데 사용된다.","actual":3,"x":[0.6080160102577132,0.2758388667730459,0.0,0.0,0.0,0.2123760960514071,0.0,0.0,0.6080160102577132,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.2930482691753046,0.0,0.0,0.2314413270729062,0.0,0.0,0.0,0.0]},{"id":"학생_07","answer":"지도학습은 입력과 출력의 관계를 학습하는 반면, 비지도학습은 입력 데이터 자체의 특징과 구조를 학습한다.","actual":3,"x":[0.3600157414037785,0.1633284855232418,0.0,0.0,0.0,0.1257511913937589,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.7745716330505092,0.3872858165252546,0.0,0.0,0.0,0.0,0.0,0.1370400113679732,0.0,0.0,0.2432439649761569,0.0]},{"id":"학생_08","answer":"지도학습은 레이블이 있는 학습 데이터를 필요로 하지만, 비지도학습은 레이블이 없는 데이터를 이용한다.","actual":3,"x":[0.0,0.5031031575139899,0.0,0.0,0.0,0.1936766304073253,0.0,0.0,0.0,0.0,0.0,0.4060770139609942,0.4240163512284889,0.0,0.0,0.4240163512284889,0.0,0.0,0.0,0.0,0.2110631902454314,0.0,0.0,0.3746339973510394,0.0]},{"id":"학생_09","answer":"지도학습은 사람이 제공한 정답을 기준으로 모델을 학습시키고, 비지도학습은 모델이 데이터에서 스스로 규칙이나 패턴을 찾아낸다.","actual":3,"x":[0.0,0.1604106921663158,0.0,0.7607342429704029,0.0,0.1235047002829231,0.0,0.3131989802921855,0.0,0.0,0.3535842145620798,0.0,0.0,0.0,0.0,0.0,0.0,0.1704186079593658,0.0,0.0,0.134591850329061,0.0,0.3317009862234969,0.0,0.0]},{"id":"학생_10","answer":"지도학습은 정답이 포함된 데이터를 사용하여 학습하고, 비지도학습은 정답이 없는 데이터를 사용하여 학습합니다.","actual":3,"x":[0.0,0.2415552197858324,0.572777677029161,0.0,0.0,0.0929900763425838,0.1949699994768863,0.0,0.532446506575695,0.0,0.0,0.1949699994768863,0.2035832242037483,0.0,0.0,0.0,0.0,0.2566256883832862,0.2237488094304813,0.0,0.1013378957118082,0.2131047023980193,0.0,0.1798732451144651,0.0]},{"id":"학생_11","answer":"지도학습의 주된 목적은 입력 데이터로부터 출력 결과를 예측하거나 분류하는 것이고, 비지도학습은 데이터 속의 숨겨진 구조나 패턴을 발견하는 것입니다.","actual":3,"x":[0.4350013372976678,0.3946944616609329,0.0,0.0,0.0,0.1519431795114446,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.4679513385942652,0.4679513385942652,0.0,0.0,0.0,0.0,0.0,0.1655832824862426,0.0,0.4080792259600236,0.0,0.0]},{"id":"학생_12","answer":"지도학습은 주로 분류와 회귀 문제에 적용되며, 비지도학습은 군집화와 차원 축소에 주로 활용됩니다.","actual":3,"x":[0.0,0.0,0.0,0.0,0.0,0.6761077952527744,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.7368027206779523,0.0,0.0,0.0,0.0]},{"id":"학생_13","answer":"지도학습은 모델의 예측값과 실제 정답을 비교해 오차를 수정하는 피드백 과정이 필수적이지만, 비지도학습에는 명시적인 정답 피드백이 존재하지 않습니다.","actual":3,"x":[0.0,0.0,0.0,0.7012432532084086,0.0,0.2276927550277134,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.628366082673229,0.0,0.0,0.2481329790323688,0.0,0.0,0.0,0.0]},{"id":"학생_14","answer":"지도학습은 데이터마다 정답을 일일이 달아야 하므로 데이터 구축 비용과 시간이 많이 드는 반면, 비지도학습은 라벨링 작업이 필요 없어 원시 데이터를 활용하기 수월합니다.","actual":3,"x":[0.0,0.7890017509154712,0.0,0.0,0.0,0.3037373115642571,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.4191135212143665,0.0,0.0,0.3310041373628626,0.0,0.0,0.0,0.0]},{"id":"학생_15","answer":"지도학습 모델의 성능은 정답과의 비교를 통해 객관적이고 명확하게 평가할 수 있으나, 비지도학습은 정답이 없어 성능 평가가 상대적으로 주관적입니다.","actual":3,"x":[0.0,0.0,0.0,0.6328279722637365,0.0,0.2054784039690548,0.4308215014983489,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.5670609052109148,0.0,0.0,0.223924421738638,0.0,0.0,0.0,0.0]},{"id":"학생_16","answer":"지도학습은 데이터에 정답이 없고, 비지도학습은 모든 데이터에 정답이 있는 학습 방법이다.","actual":2,"x":[0.0,0.3850884155500707,0.0,0.0,0.356701356241412,0.1482451970708604,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.3245532897641585,0.0,0.4091138242286165,0.0,0.375939089358103,0.1615533281766298,0.0,0.0,0.2867547346829948,0.4244143052760281]},{"id":"학생_17","answer":"지도학습은 컴퓨터가 스스로 정답을 찾고, 비지도학습은 사람이 정답을 알려주는 방식이다.","actual":2,"x":[0.0,0.0,0.0,0.0,0.0,0.2023162277876007,0.0,0.513059309439088,0.0,0.0,0.5792154009650496,0.0,0.0,0.0,0.0,0.0,0.0,0.5583342144577502,0.0,0.0,0.2204783735934789,0.0,0.0,0.0,0.0]},{"id":"학생_18","answer":"지도학습은 오직 이미지 데이터만 사용할 수 있고, 비지도학습은 오직 텍스트 데이터만 사용할 수 있다.","actual":2,"x":[0.0,0.3532447317634853,0.0,0.0,0.0,0.1359865235097215,0.0,0.0,0.0,0.9136543711035472,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.1481941802786631,0.0,0.0,0.0,0.0]},{"id":"학생_19","answer":"지도학습은 학습할 때 데이터를 전혀 사용하지 않고, 비지도학습은 많은 데이터를 사용한다.","actual":2,"x":[0.0,0.8690079792869391,0.0,0.0,0.0,0.3345368334737454,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.3645685655469909,0.0,0.0,0.0,0.0]},{"id":"학생_20","answer":"비지도학습은 항상 지도학습보다 정확한 정답을 만들어 내는 방법이다.","actual":2,"x":[0.0,0.0,0.0,0.0,0.8160643203653043,0.3391565910200123,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.4679869995997731,0.0,0.0,0.0,0.0,0.0,0.0,0.0]},{"id":"학생_21","answer":"지도학습에서는 정답을 제공하면 안 되고, 비지도학습에서는 반드시 사람이 정답을 제공해야 한다.","actual":2,"x":[0.0,0.0,0.0,0.0,0.0,0.2157338475047025,0.0,0.5470854218357647,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.5953629602314493,0.0,0.0,0.2351005074928324,0.49439573745802,0.0,0.0,0.0]},{"id":"학생_22","answer":"지도학습은 데이터를 분류할 수 없지만, 비지도학습은 모든 데이터를 정확하게 분류할 수 있다.","actual":2,"x":[0.0,0.8690079792869391,0.0,0.0,0.0,0.3345368334737454,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.3645685655469909,0.0,0.0,0.0,0.0]},{"id":"학생_23","answer":"지도학습은 인터넷이 연결되어 있어야만 사용할 수 있고, 비지도학습은 인터넷이 없어야만 사용할 수 있다.","actual":2,"x":[0.0,0.0,0.0,0.0,0.0,0.1453575891063025,0.0,0.0,0.0,0.9766158677521636,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.1584064965331016,0.0,0.0,0.0,0.0]},{"id":"학생_24","answer":"지도학습과 비지도학습은 학습 과정에서 아무런 차이가 없으며 이름만 다른 같은 방법이다.","actual":2,"x":[0.0,0.0,0.0,0.0,0.702881645594116,0.2921178353974904,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.3183415682982276,0.0,0.0,0.5650515095307833,0.0]},{"id":"학생_25","answer":"지도학습은 정답이 있는 데이터를 사용하고 비지도학습은 정답이 없는 데이터를 사용함.","actual":2,"x":[0.0,0.2275307657319738,0.5395227789495689,0.0,0.0,0.087591165674093,0.1836502366418345,0.0,0.5015331958460449,0.0,0.0,0.1836502366418345,0.1917633861703856,0.0,0.0,0.1917633861703856,0.2352467231773821,0.2417262580213084,0.2107581777221476,0.222124856049086,0.0954543190141693,0.2007320568799798,0.0,0.0,0.0]},{"id":"학생_26","answer":"지도학습은 사람이 정답을 알려주고 비지도학습은 데이터의 특징을 스스로 찾아가는 학습 방법","actual":2,"x":[0.0,0.2103281971841211,0.0,0.0,0.3896474168625423,0.1619375903405469,0.0,0.4106620075952348,0.0,0.0,0.4636145471182136,0.0,0.0,0.0,0.0,0.0,0.0,0.2234504327277485,0.0,0.0,0.1764749023465087,0.0,0.0,0.3132403050542724,0.4636145471182136]},{"id":"학생_27","answer":"지도학습: 정답 있음. 비지도학습: 정답 없음.","actual":2,"x":[0.0,0.0,0.0,0.0,0.0,0.1564389481638202,0.3280016840646158,0.0,0.0,0.0,0.0,0.3280016840646158,0.0,0.0,0.0,0.3424918734435856,0.0,0.431726205004878,0.376416815394981,0.3967178490425864,0.1704826411356584,0.3585100346524112,0.0,0.0,0.0]},{"id":"학생_28","answer":"지도학습은 정답이 있는 데이터로 학습하고 비지도학습은 정답 없이 데이터의 패턴을 찾아서","actual":2,"x":[0.0,0.3092218025742143,0.0,0.0,0.0,0.1190392782803946,0.2495867186790242,0.0,0.0,0.0,0.0,0.2495867186790242,0.2606127560313882,0.0,0.0,0.2606127560313882,0.3197080428071756,0.3285139440128241,0.2864273031949849,0.3018749933138567,0.129725562580954,0.2728014748386819,0.3197080428071756,0.2302609280746772,0.0]},{"id":"학생_29","answer":"정답이 있는 데이터 비지도학습은 정지도학습은 답이 없는 데이터로 학습하는 방법","actual":2,"x":[0.0,0.3502488148929997,0.0,0.0,0.3244299808806787,0.134833203209918,0.0,0.0,0.0,0.0,0.0,0.2827014515232323,0.2951904043832252,0.0,0.0,0.2951904043832252,0.362126351288243,0.1860503020945648,0.0,0.341927243725431,0.0,0.0,0.0,0.2608115485484307,0.3860168248224973]},{"id":"학생_30","answer":"정답이 없는 데이터를 사람이 컴퓨터한테 안 알려지도학습은 주고 비지도학습은 정답을 알려주는 학습임.","actual":1,"x":[0.0,0.2161446596513038,0.0,0.0,0.0,0.166415848267216,0.348920004432197,0.4220185455480829,0.0,0.0,0.0,0.348920004432197,0.364334306211628,0.0,0.0,0.0,0.0,0.4592595607957983,0.4004228126770735,0.0,0.0,0.0,0.0,0.0,0.0]},{"id":"학생_31","answer":"지도학습은 비슷한 데이터를 찾는 학습이고 비지도학습은 정답을 맞히는 학습을 하는 것.","actual":1,"x":[0.0,0.3481683755292656,0.0,0.0,0.0,0.2680646176824098,0.5620444721086562,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.3698903676050007,0.0,0.0,0.2921290673065704,0.0,0.0,0.5185247133819452,0.0]},{"id":"학생_32","answer":"지도학습은 정답 데이터를 사용하지 않으며 비지도학습은 정답 데이터를 꼭 사용해야 함음.","actual":1,"x":[0.0,0.5074990689725716,0.0,0.0,0.0,0.1953688982974217,0.4096251503065469,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.5391615964433887,0.0,0.0,0.2129073748477888,0.4477255269273835,0.0,0.0,0.0]},{"id":"학생_33","answer":"지도학습은 데이터를 분류하지 않고 비지도학습은 사람이 정해준 종류대로만 데이터를 분류하는 학습 방법","actual":1,"x":[0.0,0.4515505080320836,0.0,0.0,0.4182641495368485,0.1738307135389783,0.0,0.4408221071680044,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.1894356840317518,0.0,0.0,0.3362454981715118,0.497663620677148]},{"id":"학생_34","answer":".","actual":0,"x":[0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0]}];
const FEATURE_NAMES = ["tfidf_구조", "tfidf_데이터", "tfidf_데이터 사용", "tfidf_모델", "tfidf_방법", "tfidf_비지도학습", "tfidf_비지도학습 정답", "tfidf_사람", "tfidf_사용", "tfidf_사용할", "tfidf_스스", "tfidf_없", "tfidf_없 데이터", "tfidf_입력", "tfidf_입력 데이터", "tfidf_있", "tfidf_있 데이터", "tfidf_정답", "tfidf_정답 없", "tfidf_정답 있", "tfidf_지도학습", "tfidf_지도학습 정답", "tfidf_패턴", "tfidf_학습", "tfidf_학습 방법"];

function gini(labels){
 const counts={}; labels.forEach(v=>counts[v]=(counts[v]||0)+1);
 let s=1; for(const k in counts){const p=counts[k]/labels.length;s-=p*p;} return s;
}
function majority(labels){
 const counts={}; labels.forEach(v=>counts[v]=(counts[v]||0)+1);
 return Number(Object.keys(counts).sort((a,b)=>counts[b]-counts[a]||Number(a)-Number(b))[0]);
}
function shuffle(a){
 const x=a.slice(); for(let i=x.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[x[i],x[j]]=[x[j],x[i]];} return x;
}
function buildTree(X,y,depth,maxDepth,minLeaf,mtry){
 const prediction=majority(y);
 if(depth>=maxDepth || y.length<minLeaf*2 || new Set(y).size===1) return {leaf:true,value:prediction};
 const p=X[0].length, features=shuffle([...Array(p).keys()]).slice(0,Math.min(mtry,p));
 let best=null, bestGain=0, parent=gini(y);
 for(const f of features){
  const vals=[...new Set(X.map(r=>r[f]))].sort((a,b)=>a-b);
  if(vals.length<2) continue;
  // Test thresholds between adjacent observed values; cap to avoid excessive work.
  let thresholds=vals.length>12?Array.from({length:11},(_,i)=>vals[Math.floor((i+1)*vals.length/12)]):vals.slice(1);
  for(const t of thresholds){
   const li=[],ri=[],ly=[],ry=[];
   for(let i=0;i<X.length;i++){if(X[i][f]<=t){li.push(X[i]);ly.push(y[i]);}else{ri.push(X[i]);ry.push(y[i]);}}
   if(ly.length<minLeaf||ry.length<minLeaf)continue;
   const gain=parent-(ly.length/y.length)*gini(ly)-(ry.length/y.length)*gini(ry);
   if(gain>bestGain+1e-10){bestGain=gain;best={f,t,li,ri,ly,ry};}
  }
 }
 if(!best)return {leaf:true,value:prediction};
 return {leaf:false,f:best.f,t:best.t,left:buildTree(best.li,best.ly,depth+1,maxDepth,minLeaf,mtry),right:buildTree(best.ri,best.ry,depth+1,maxDepth,minLeaf,mtry)};
}
function predictTree(tree,x){if(tree.leaf)return tree.value;return predictTree(x[tree.f]<=tree.t?tree.left:tree.right,x);}
function trainForest(X,y,treeCount=121){
 const trees=[],mtry=Math.max(2,Math.floor(Math.sqrt(X[0].length)));
 for(let t=0;t<treeCount;t++){
  const bx=[],by=[];
  for(let i=0;i<X.length;i++){const j=Math.floor(Math.random()*X.length);bx.push(X[j]);by.push(y[j]);}
  trees.push(buildTree(bx,by,0,6,2,mtry));
 }
 return trees;
}
function predictForest(forest,x){
 const votes={};forest.forEach(tree=>{const p=predictTree(tree,x);votes[p]=(votes[p]||0)+1;});
 return Number(Object.keys(votes).sort((a,b)=>votes[b]-votes[a]||Number(a)-Number(b))[0]);
}
function runGrading(){
 const btn=document.getElementById('gradeBtn');btn.disabled=true;btn.textContent='채점 중...';
 // Each record is held out: it is never used to train the forest that predicts it.
 const outcomes=DATA.map((row,i)=>{
  const train=DATA.filter((_,j)=>j!==i),X=train.map(r=>r.x),y=train.map(r=>r.actual);
  const forest=trainForest(X,y,121);
  return {...row,predicted:predictForest(forest,row.x)};
 });
 const correct=outcomes.filter(r=>r.predicted===r.actual).length;
 document.getElementById('accuracy').textContent=(correct/outcomes.length*100).toFixed(1)+'%';
 document.getElementById('correct').textContent=correct+' / '+outcomes.length;
 document.getElementById('total').textContent=outcomes.length+'개';
 const root=document.getElementById('results');root.innerHTML='';
 outcomes.forEach(r=>{
  const match=r.predicted===r.actual;
  const card=document.createElement('article');card.className='card '+(match?'match':'miss');
  const left=document.createElement('div');
  const sid=document.createElement('div');sid.className='student';sid.textContent=r.id;
  const answer=document.createElement('div');answer.className='answer';answer.textContent=r.answer;
  left.append(sid,answer);
  const scores=document.createElement('div');scores.className='scores';
  const pred=document.createElement('div');pred.className='score pred';pred.innerHTML='<small>랜덤 포레스트 예측</small><b>'+r.predicted+'점</b>';
  const actual=document.createElement('div');actual.className='score';actual.innerHTML='<small>실제 총점</small><b>'+r.actual+'점</b>';
  scores.append(pred,actual);card.append(left,scores);root.append(card);
 });
 document.getElementById('stats').style.display='grid';
 document.getElementById('resultSection').style.display='block';
 document.getElementById('methodNote').style.display='block';
 btn.textContent='다시 채점하기';btn.disabled=false;
}
</script>
</body>
</html>
