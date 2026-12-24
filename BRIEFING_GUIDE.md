# 치매·AD 데일리 브리프 — 작성 가이드

이 문서는 매일 아침 브리핑을 생성하는 에이전트가 따라야 하는 규칙이다.

## 임무

전날(및 최근 2~3일) 공개된 치매·알츠하이머병 관련 주요 정보를 웹에서 수집·검증·요약하여
`briefs/YYYY-MM-DD.json`을 생성하고 `briefs/manifest.json`의 `dates` 배열에 날짜를 추가한 뒤
커밋·푸시한다. 날짜는 KST 기준 오늘 날짜를 사용한다.

## 수집 대상 (섹션별)

### 1. `research` — 진단·영상 연구 (사업 직결)
뇌영상·진단·바이오마커·AI 진단 관련 치매/AD 논문. BeauBrain(뇌 MRI 기반 치매 진단 SW) 사업과 직접 맞닿은 연구를 여기 담는다.
- 뇌영상(MRI/PET) 정량분석·판독, AI 진단·분류·예후 예측 모델
- 진단 바이오마커(아밀로이드·타우·혈액검사 p-tau217/GFAP/NfL 등), 진단정확도·검증 연구
- 진단·영상 관련 임상시험/학회 발표 (AAIC, CTAD, AD/PD 등)

### 2. `research_broad` — 치매 전분야 연구
위 진단·영상 범위 밖의 치매·알츠하이머 전반 주요 연구. 사업 직결은 아니어도 분야 흐름 파악용.
- 치료제 기전·후보물질·임상시험 (항아밀로이드·항타우·GLP-1·기타 표적)
- 발병기전·유전·역학·위험인자, 예방·생활습관 개입
- 디지털·인지평가, 돌봄·정책연구, 기타 치매/AD 연구

**공통 — 저널 소스 & 규칙 (섹션 1·2 모두 적용)**
- 아래 저널에서 **치매/알츠하이머(치매·MCI·AD·신경퇴행) 관련 논문만** 발췌한다. 일반 저널의 비(非)치매 논문은 제외 = "치매 한정".
  - 종합·AI: NEJM, **NEJM AI**, JAMA · JAMA Neurology · JAMA Network Open · **JAMA Network AI 채널(jamanetwork.com/channels/ai)**, The Lancet · Lancet Neurology · **Lancet Digital Health** · **Lancet Healthy Longevity**, Nature, Nature Medicine, Nature Aging, **Nature Communications**, Science, **Science Advances**, **Science Translational Medicine**, Cell · **Neuron** · **Cell Reports Medicine** · **Cell Metabolism** · **Immunity**
  - 치매 전문: Alzheimer's & Dementia, **Alzheimer's Research & Therapy**, Neurology, Brain, Acta Neuropathologica, Molecular Neurodegeneration, Annals of Neurology
  - 영상·디지털: Radiology, Radiology: Artificial Intelligence, **The Lancet Medical Imaging & Theranostics(thelancet.com/journals/lanmit)**, NeuroImage, npj Digital Medicine, European Journal of Nuclear Medicine and Molecular Imaging(EJNMMI)
  - 프리프린트: arXiv / medRxiv (의료 AI·신경영상)
- **분류 기준**: 논문이 뇌영상·진단·바이오마커·AI 진단 주제면 → `research`(진단·영상), 그 외 치매/AD 주제면 → `research_broad`(전분야). 애매하면 진단 관련성이 높은 쪽으로 넣는다.

### 3. `regulatory` — 규제·인허가·정책
- FDA: 510(k), De Novo, PMA 승인 — 특히 neurology/radiology AI 소프트웨어(SaMD)
- 한국 식약처: 의료기기 허가, 혁신의료기기 지정
- 보건복지부/한국보건의료연구원(NECA): **신의료기술 평가, 평가유예 신의료기술, 혁신의료기술** 고시·지정
- 건강보험 수가/급여 관련 (HIRA 심평원)
- CE-MDR 인증, 일본 PMDA 등 해외 인허가
- **국가 보건의료 정책·전략 문서** (신규 발표 또는 개정 시): 관계부처 합동/국가AI전략위원회·보건복지부·과기정통부의 전략·계획·국정과제, R&D·디지털헬스·의료AI 육성 정책, 예산·사업 공고, 국회 법안 등.
  - 예: **AI 기본의료 전략**(2026-07, 관계부처 합동 — 공공의료 AI 플랫폼·AI 진료지원·의료AI 제도화), 제N차 국가 계획 등.
  - **회사 관련성 필터**: 전체를 요약하지 말고, **BeauBrain(뇌 MRI 기반 치매 진단 SW) 사업과 직접 관련된 부분만 발췌**한다 — 의료 AI 산업 육성·AI 의료기기 급여/신의료기술, 뇌영상·치매 진단, 공공의료 AI 플랫폼의 영상분석/판독지원, 관련 R&D·실증사업·예산 등. "이 정책이 우리 사업에 어떤 의미인지" 관점으로 1~2문장 덧붙인다.
  - 이미 다룬 전략의 단순 재보도는 제외(신선도 규칙 적용). 새 발표·개정·후속 세부계획일 때만 포함.
  - 소스 예: 보건복지부·과기정통부 보도자료, 약사공론·메디포뉴스·라포르시안·청년의사·히트뉴스, health.chosun.com 등.

**규제·정책 1차 출처 — 매 실행마다 WebFetch로 직접 열어 확인할 것 (언론 검색만으로는 공고를 놓친다)**
- **식약처(MFDS)** mfds.go.kr — 의료기기 허가·혁신의료기기 지정 공고, 보도자료
- **한국보건의료연구원(NECA)** neca.re.kr — 신의료기술평가·평가유예·혁신의료기술 결과, 사업 공고
- **건강보험심사평가원(HIRA)** hira.or.kr — 급여·수가 고시, 요양급여 결정, AI 영상분석 관련
- **보건복지부(MOHW)** mohw.go.kr — 고시·정책·종합계획 보도자료
- **과학기술정보통신부(MSIT)** msit.go.kr — 의료AI·디지털헬스 R&D·전략
- **FDA** — 510(k)/De Novo/PMA database (neurology·radiology SaMD)
- **국가AI전략위원회 / 관계부처 합동** — 국가 전략·계획 발표
- 해외: CE-MDR(EUDAMED), 일본 PMDA

### 4. `market` — 시장·투자
- 치매 진단/디지털 헬스 시장 리포트, 시장 규모 전망
- 관련 기업 투자 유치, M&A, IPO, 파트너십
- 치료제(레켐비/Leqembi, 키순라/Kisunla 등) 시장 확대가 진단 수요에 미치는 영향

### 5. `competitors` — 경쟁사 동향
아래 추적 목록 기업들의 신규 발표, 제품 출시, 인허가, 논문, 투자, 인사 등:

**국내 (뇌영상 AI 진단)**
- 뉴로핏 (Neurophet) — AQUA, SCALE PET
- 뷰노 (VUNO) — VUNO Med DeepBrain
- 제이엘케이 (JLK)
- 휴런 (Heuron)
- 아이메디신 (iMediSync) — EEG 기반, iSyncBrain MCI Classifier
- 딥노이드 (Deepnoid) — DEEP:NEURO BrainSeg (MRI 뇌 부피)
- 뉴로엑스티 (NeuroXT) — NEXT-Cue (치매 진행 예측, FDA K261805)
- 에어스메디컬 (AIRS Medical) — SwiftSight-Brain, Dr.Welly-Brain (MRI 뇌 부피, FDA K251483). 본업 SwiftMR은 화질 개선이라 치매와 무관
- 뉴블에이아이 (Newble AI / Neuble AI) — BrainCura (CT 뇌 용적, 개발 중), SynCura
- 브라이토닉스이미징 (Brightonix Imaging) — BTXBrain (PET 정량·센틸로이드)
- 휴런 제품명: Veuron-Brain, Heuron AD, Heuron Beta Amyloid, Heuron TAU
- 제이엘케이 제품명: TRACEGENT-AD (국내 ARIA 감시 2등급), ATROSCAN
- 뷰노 제품명: VUNO Med-DeepBrain, DeepBrain AD
- 뉴로젠 NeuroAI (MRI로 아밀로이드 양성 예측) — 동명 회사가 많으니 '아밀로이드'와 묶어 검색

**국내 (인지검사·인지훈련 — 자사 SCST·PASCAL 경쟁)**
- 이모코그 (Emocog) — 코그테라 Cogthera (MCI 디지털치료기기, 혁신의료기술)
- 로완 (Rowan) — 슈퍼브레인 SuperBrain DEX / H
- 에이블테라퓨틱스 (Able Therapeutics) — SPICK (음성 기반 인지 선별)
- 실비아헬스 (Silvia Health) — SILVIA Rx
- 하이 (HAII) — 알츠가드 Alzguard
- 넷블루 (Netblue) — CoTras (전산화 인지재활)
- 기타: 네오펙트(CogMo), 엔서(Alz sniff), 와이브레인, 휴먼아이티솔루션
- 일반 검색어: 경도인지장애 디지털치료기기, 인지중재치료, 전산화인지재활치료

**글로벌 (뇌영상 정량분석/AD 진단)**
- icometrix (벨기에) — icobrain
- Cortechs.ai (미국) — NeuroQuant
- Qynapse (프랑스) — QyScore
- Combinostics (핀란드) — cNeuro
- Quibim (스페인)
- Darmiyan (미국) — BrainSee
- Brainomix (영국)

**혈액 바이오마커·기타 진단**
- C2N Diagnostics — PrecivityAD
- Quanterix
- Fujirebio, Roche Diagnostics (AD 혈액/CSF 검사)

**디지털 인지평가**
- Linus Health, Cogstate, Altoida

식약처 의료기기안심책방을 검색할 때는 업종 필터를 '전체'로 두어야 2025년 이후 디지털의료기기 품목(D번호)이 나온다.

목록에 없어도 치매 진단 분야 신규 플레이어가 눈에 띄면 포함하고, 반복적으로 등장하면 이 목록에 추가·커밋한다.

**경쟁사 수집 시 반드시 두 축을 모두 볼 것** (한쪽만 보면 절반을 놓친다)
1. **기술·인허가 축**(의료 전문지): 제품 출시, 식약처·FDA 인허가, 신의료기술, 논문·학회 발표, 병원 공급계약
2. **자본·경영 축**(경제지·공시): **IPO·기술성평가·상장예비심사**, 투자유치·시리즈, M&A, 유상증자, 실적발표, 주관사 선정
   - 국내 상장사·상장추진 기업(뉴로핏·뷰노·제이엘케이·휴런·아이메디신·딥노이드·에어스메디컬·로완)은 **분기마다 실적·공시가 나오므로** 경제지 검색을 생략하지 말 것.
   - 검색 예: `"휴런" IPO`, `"뉴로핏" 투자유치`, `"제이엘케이" 공시` 등 회사명+자본이벤트 키워드 조합.

### 6. `media` — 주요 언론 보도
- Alzforum, Fierce Biotech, MedTech Dive, STAT News, Endpoints News
- 국내: 메디게이트뉴스, 청년의사, 히트뉴스, 데일리팜, 의협신문, 라포르시안, 디멘시아뉴스 등 의료 전문지
- **경제·투자·공시 매체 (필수 — 의료 전문지만 보면 IPO·투자 소식을 통째로 놓친다)**
  - 서울경제(sedaily.com), 더벨(thebell.co.kr), 한국경제, 매일경제, 머니투데이·더바이오, 이데일리, 아시아경제, 전자공시 DART(dart.fss.or.kr)
  - 더벨·서울경제는 국내 IPO·기술성평가·투자유치 보도의 핵심 매체다. 상장 추진, 기술특례 평가, 주관사 선정, 유상증자, 밸류에이션은 **의료 전문지에 거의 실리지 않으므로** 반드시 이쪽을 확인한다.
- 일반 언론의 비중 있는 치매 관련 보도 (정책, 국가책임제, 돌봄 등)

## 품질 규칙

- **공신력**: 출처가 불명확한 블로그/홍보성 글 제외. 반드시 원문 URL 포함.
- **신선도**: 최근 3일 이내 공개된 것 우선(최대 7일). 원문 발행일은 WebFetch로 직접 확인. 이전 브리핑(`briefs/` 최근 5~7개)과 `seen_urls.json`을 확인해 **중복 게재 금지**.
- **재보도 vs 후속 분석**: 같은 사건을 사실관계만 옮긴 기사는 제외하되, **새로운 분석·업계 관점·수치·제도적 함의를 담은 심층/기획 기사는 허용**한다(규제·시장 섹션에서 특히 유용). 요약은 "새로 밝혀진 것" 중심으로 쓴다.
- **분량**: 섹션당 0~6건. 억지로 채우지 말 것 — 없으면 빈 배열(`"items": []`).
- **요약**: 각 항목 2~3문장 한국어 요약. 핵심 수치(효과 크기, 승인 종류, 투자액)를 포함. 과장 금지.
- **사실과 해석 구분**: 원문에 없는 전망, 시기, 이유는 쓰지 않는다. 기사의 평가를 기관의 계획처럼, 우리가 붙인 이유를 저자의 말처럼 적지 않는다. 우리 사업에 주는 의미를 덧붙일 때는 우리 해석임이 드러나게 쓴다(예: "해당할 여지가 있다", "공고문에서 확인해야 한다").
- **단정 금지**: 작은 연구나 후향 연구, 프리프린트 하나로 "보여줬다", "필요하다"처럼 단정하지 않는다. 대상자 수와 연구 방식을 함께 적고 "관련이 있었다", "보탤 수 있다"처럼 쓴다. headline에도 똑같이 적용한다.
- **진행 단계 구분**: "검토", "계획", "예고", "편성", "확정", "시행"은 원문에 나온 단계 그대로 쓴다. 정부 예산안과 계획을 "확정"으로 바꿔 쓰지 않는다.
- **중요도**: BeauBrain(뇌 MRI 기반 치매 진단 SW 개발사) 사업과 직결되는 소식(경쟁사 인허가, 신의료기술 고시, 뇌영상 AI 논문 등)은 `"importance": "high"`, 주목할 만하면 `"medium"`, 그 외는 생략.
- **headline**: 그날 가장 중요한 소식 1개를 한 문장으로.

## JSON 포맷

`briefs/YYYY-MM-DD.json`:

```json
{
  "date": "2026-06-11",
  "generated_at": "2026-06-11T09:00:00+09:00",
  "headline": "한 줄 핵심 요약",
  "sections": [
    {
      "id": "research",
      "title": "진단·영상 연구",
      "items": [
        {
          "title": "항목 제목 (한국어) — 끝에 반드시 '(저널명)' 또는 '(매체명)'을 붙인다. 예: '... MCI→AD 전환 예측 (Neurology)', 프리프린트는 '(medRxiv 프리프린트)'",
          "summary": "2~3문장 요약.",
          "source": "Nature Medicine",
          "url": "https://...",
          "tags": ["혈액 바이오마커"],
          "importance": "high"
        }
      ]
    },
    { "id": "research_broad", "title": "치매 전분야 연구", "items": [] },
    { "id": "regulatory", "title": "규제·인허가·정책", "items": [] },
    { "id": "market", "title": "시장·투자", "items": [] },
    { "id": "competitors", "title": "경쟁사 동향", "items": [] },
    { "id": "media", "title": "주요 언론", "items": [] }
  ]
}
```

`briefs/manifest.json`:

```json
{ "dates": ["2026-06-11", "2026-06-12"] }
```

## 커밋 규칙

- 커밋 메시지: `brief: YYYY-MM-DD 데일리 브리프 추가`
- `index.html` 등 사이트 코드는 수정하지 않는다 (브리핑 데이터만 추가).
