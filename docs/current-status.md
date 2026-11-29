# 현재 구현·검증 상태

기준일: 2026-11-28. 이 문서는 Legal Reviewer 저장소의 현재 아키텍처, 실행 경로, 검증 상태 및 운영 판단을 통합 정리한 현황 문서이다.

---

## 1. 시스템 구성 및 아키텍처

```mermaid
flowchart TB
    subgraph Client["프론트엔드 (법령검토 워크벤치)"]
        UI_Input["검토 요청 입력 / 첨부문서(HWPX/DOCX/PDF/XLSX/CSV/TXT) / 기본·심화분석 선택"]
        UI_Presets["6대 빠른 프리셋 + 사전 컨설팅감사"]
        UI_Tabs["4대 결과 탭 (공식근거 / 개정·영향 / 외부질의 / 법률검토의견서)"]
        UI_Studio["보고서 스튜디오 · 검토 이력 & HWPX/PDF/DOCX/MD 다운로드"]
    end

    subgraph Server["백엔드 (Node.js/Express ESM)"]
        API_Router["Law API Router (/api/law)"]
        WB_Builder["Law Workbench Engine"]
        Progress["실시간 진행률 스트리머 (NDJSON Stream)"]
        ReRanker["시맨틱 Re-ranking 엔진"]
        Verifier["조문 실존성 검증기 (Factuality Verifier)"]
        LLM_Engine["IRAC 법리 추론 엔진 (Ollama / LG EXAONE / OpenAI / Claude / Gemini)"]
        Doc_Parser["정밀 문서 파서 (HWPX/DOCX/PDF/Excel)"]
        Export_Engine["공공 표준 서식 생성기 (HWPX/DOCX/PDF/MD)"]
        Cache_DB["SQLite L2 WAL 캐시 DB"]
    end

    subgraph External["외부 연동"]
        Law_DRF["국가법령정보센터 DRF API (법령/조문/행정규칙/자치법규/판례)"]
        LLM_Service["로컬 Ollama (gemma4:e2b / bge-m3) 또는 클라우드 LLM"]
    end

    UI_Input --> API_Router
    API_Router --> Doc_Parser
    API_Router --> WB_Builder
    WB_Builder <--> Cache_DB
    WB_Builder <--> Law_DRF
    WB_Builder --> ReRanker
    WB_Builder --> LLM_Engine
    WB_Builder --> Progress
    LLM_Engine <--> LLM_Service
    LLM_Engine --> Verifier
    Verifier --> API_Router
    API_Router --> UI_Tabs
    UI_Tabs --> UI_Studio
    UI_Studio --> Export_Engine
```

### 핵심 모듈 매핑
- `server/law/lawWorkbench.js`: 공식 법령·판례·해석례 자료와 첨부문서를 결합하여 검토 컨텍스트 수집 및 파이프라인 제어.
- `server/law/lawWorkbenchReview.js`: 기본 단일 호출 검토, 단계형 위임, 조문 실존성 검증 및 폴백 처리.
- `server/reasoning/`: 단계형 검토(S0~S7) — 근거 등록부(S0), 쟁점 추출(S1), 추가 조사(S2), 요건 분해(S3), 쟁점별 포섭(S4), 검증 원장(S6), 공백 산출(S7), 종합(S5), 분석 수준(`analysisDepth.js`), 외부 전송 게이트(`externalGate.js`) 및 외부 재검토(`escalation.js`).
- `server/privacy/`: 외부 LLM 전송 전 자동 비식별(`deidentify.js`) 및 전송 감사 로그(`auditLog.js`).
- `server/law/progressReporter.js`: 검토 단계별 진행률 및 세부 상태를 NDJSON 스트림으로 실시간 전송.
- `server/law/manualLearning*.js`: 비식별 질의서 생성, 질문별 답변 카드 반입, 승인·지식 관리 및 재검토 루프.
- `server/law/tools/toolRegistry.js`: 17개 공식 법령 도구 및 인프라 실행 모듈.
- `public/js/`: 3단 도크 워크벤치 UI(4대 결과 탭, `analysisDepthView.js`, `externalLlm.js`, `learningTab.js`), 검토 이력 관리(IndexedDB), 보고서 스튜디오.
- `server/export/`: 검토 결과와 제한 사항을 반영한 HWPX, PDF, DOCX, Markdown 표준 공문서 패키징.

---

## 2. 실행 경로

1. **기본 검토 및 분석 수준 경로 (`BASIC` / `DEEP` / Monolithic)**
   - 웹 UI에서는 `기본분석`(`BASIC`, 기본 선택) 또는 `심화분석`(`DEEP`)을 선택해 단계형 파이프라인(`staged` S0~S7)으로 실행한다. `기본분석` 직후 결과 배너에서 `심화분석 실행`을 누르면 `deepenReviewId`로 서버 세션(3시간 보관)의 사실·쟁점·공식 근거를 재사용해 판단·검증 단계만 전체 수행한다.
   - `analysisDepth`를 지정하지 않은 일반 API 직접 호출은 기존 단일 호출(`monolithic`) 경로를 유지하며, 입력 문서 및 컨텍스트가 모델 예산을 초과하면 토큰 안전을 위해 단계형 분할 검토(`staged`)를 먼저 시도한다.
2. **판례·해석례 선별 및 본문 수집**
   - 판례·해석례는 공식 검색 목록을 먼저 조회하고, LLM을 통해 묶음별 적합도를 선별한 뒤 통과·불확실 후보의 공식 본문만을 2단계로 정밀 조회한다.
   - 명시 인용 후보는 강제 보존하며, 목록 판정 자체는 법적 근거가 될 수 없으므로 공식 본문이 확인된 자료만 인용한다.
3. **토큰 안전 단계형 파이프라인 (Staged S0~S7)**
   - 근거 등록부(S0) → 쟁점 후보(S1) → 근거 조사(S2) → 요건 분해(S3) → 사실 포섭(S4) → 주장·근거 검증(S6) → 공백 산출(S7) → 종합(S5)으로 분리 실행.
   - 개별 호출 전 입력 토큰 예산을 엄격히 사전 검사하며, 예산 초과 시 조각별 분할·병합을 수행한다.
4. **외부 전문가 질의 (Manual Learning Loop)**
   - 소형 로컬 LLM이 스스로 판단하기 어려운 법리적 공백은 비식별 질의서로 자동 추출한다.
   - 사용자가 외부 전문가 또는 고성능 AI로부터 받은 답변을 반입하면 질문별 지식 카드로 승인하고, 기존 사건의 공식 근거 스냅샷과 결합하여 해당 요건만 정밀 재검토한다.
5. **UI 및 진행 현황**
   - 3단 도크 레이아웃(좌측 입력 도크 · 중앙 결과 패널 · 우측 보조 도크)을 제공하며, 중앙 결과 패널은 `1. 공식 법령 & 근거`, `2. 개정 & 영향 분석`, `3. 외부 전문가 질의`, `4. 법률검토의견서`의 4개 핵심 탭으로 구성된다.
   - 우측 보조 도크에서는 `보고서 스튜디오`(비주얼 공문서/소스 편집 및 HWPX·PDF·DOCX·MD 내보내기)와 `검토 이력`(브라우저 `IndexedDB` 영구 보관 및 복원)을 제공한다.
   - 단계형 결과의 쟁점·요건 표는 `4. 법률검토의견서` 탭 내 IRAC 구조화 테이블로 표시된다.

---

## 3. 검증 상태

- **단위 테스트 (`npm test`)**: 2026-11-28 실측 기준 **381건 전부 통과** (외부 통신 격리 픽스처 기반 회귀 검증).
  - 2026-11-23의 실패 3건은 사용자 `.env`의 `LLM_MODEL_BUDGETS`가 시험에 새어 든 탓이었다. `test/setup.js`가 시험 중 이 값과 `LLM_SECTION_BUDGETS`를 비워 기본 예산으로 시험하도록 고쳤다.
  - 분석 스킬 시험(`test/skills.test.js` 17건, `test/workbenchRoute.test.js` 스킬 API 1건, `test/goldSet.test.js` 위반 소지 채점 1건)을 더했다.
  - 법령 API 파서, 다중 포맷 문서 파서, 조문 실존성 검증, 시맨틱 Re-ranking, 진행률 NDJSON 스트리밍, 시점 검토, 취소 제어, 분석 수준(`analysisDepth.test.js`), 비식별·외부 전송 게이트 등 전 범위 포함.
- **실제 API 및 모델 검증 상태**:
  - 로컬 Ollama (`gemma4:e2b`) 환경에서 5개 실무 샘플(취업규칙, 용역계약, 영업정지, 개인정보, 사전컨설팅)에 대한 진단 측정을 수행함 ([단계형 비교 기록](audit/pipeline-comparison-2026-09-23.md)).
  - 단계형 검토는 파싱 5/5건 성공 및 규칙 기반 폴백 0건을 달성하였으나, 일부 샘플의 쟁점 생략 및 시간 지연이 관찰되어 현재 기본 검토는 단일 호출을 우선 유지하고 초과 시 단계형으로 전환하도록 운영 중이다.
  - 생략 쟁점은 공식 근거 공백(`MISSING_AUTHORITY`) 및 `HUMAN_REVIEW_REQUIRED` 게이트로 명시 처리되며, 사실 확인 공백은 사용자 확인 경로로 분리된다.

### 계약서 사전검토 보강

- `contract_risk` 단계형 경로는 계약 조항과 별표를 D 근거로 분리한 뒤, 위험 조항별 `DF` 확정 문서 사실을 코드에서 생성한다. D는 계약 문언의 근거이며 법률상 권위로 사용하지 않는다.
- 제7·11·14·17·19·22·25조와 대금 지급 별표를 독립 후보로 확인한다. 제11조의 지체상금과 별도 위약벌은 다른 쟁점으로 둔다.
- 각 결과에 문언상 위험, 검증된 문서 ID, 법적 효력 판단 상태, 필요한 추가 사실을 따로 저장한다. 누락 조항은 법적 필수 여부를 단정하지 않는 권고 항목과 사실 확인 항목으로 구분한다.
- 화면과 내보내기에서는 A23 같은 내부 근거 번호를 조문명·조문 제목으로 바꾸고, 출처 표시에는 짧은 조문 첫머리를 덧붙인다. 미검증 경고는 사용자가 확인할 내용을 설명하며 내부 번호는 원본 데이터에 보존한다.
- 계약 쟁점은 기본 5개 상한으로 삭제하지 않는다. 문서 연결률과 문서 문언 검증률을 진단 지표로 남기며, 공식 근거와 실제 사건 사실이 부족할 때는 기존 검토 게이트를 유지한다.
- 실제 DOCX 샘플을 이용한 회귀 테스트는 위험 종류 9개, 비밀유지 조항 부재, 지급 별표 분리, 문서 출처 위치 일치 및 단계형 경로를 검증한다. 실제 LLM·법령 API 실행 결과는 별도로 기록한다.
- 01–05 샘플 독립 검토에서 개인정보 XLSX·CSV의 12개 데이터 행을 독립 문서 출처로 분리하고, 단계형 검토의 행별 판단 연결률을 보고서와 검토 게이트에 남기도록 보강했다. 식품위생법 시행규칙 대용 인용과 2021년 지방자치법 조례 조문 번호도 교정했다. 독립 검토의 잠정 결론과 과거 시스템 출력의 차이는 [샘플 비교 기록](audit/review-samples-independent-2026-09-25.md)에 있다.
- 실제 단계형 결과 JSON은 `node test/benchmark/contractAcceptance.js <결과 JSON 경로>`로 샘플 수용 지표를 계산할 수 있다. `authorityRecall`은 법령 후보 5종의 공식 본문 회수율, `authorityOfficialRate`는 표시 근거의 공식성·시점 유효성 비율이다. `authorityPrecision`은 표시 근거가 해당 쟁점의 명제에 대해 S6 지지 판정을 받은 비율이다. `ruleAuthorityAccuracy`는 모델이 제안한 명제·근거 쌍의 검증 통과율이므로 두 지표를 함께 본다.
- v2 정밀화에서는 근거 후보와 최종 적용 근거를 분리하고, S6 검증을 통과한 명제별 근거만 본문에 표시한다. S5는 쟁점별 압축 입력을 사용하며, 계약서 보고서는 요약 본문과 검증 부록으로 나눈다.
- 후속 외부 답변이 원 검토에서 수집하지 않은 조문을 인용하면, 재검토 직전에 해당 조문만 공식 API에서 확인해 별도 보충 목록에 저장한다. 원 검토의 근거 해시와 기존 근거 번호는 유지하며, 공식 본문을 확보하지 못한 인용은 계속 제외한다.
- 외부 전문가 질의서의 단계형 검토 입력이 로컬 AI 예산을 넘으면 질문별 관련 쟁점·사실만 추려 예산에 맞는 묶음으로 추상화한다. 저장된 계약 검토 이력의 질문 9건을 실제 로컬 모델로 재현해 질의 9건과 공백 연결 9건을 모두 보존했다(질의서 저장은 메모리 DB에서 검증).
- 샘플 계약의 전속관할과 법정 분쟁절차 포기는 별도 쟁점이다. 존재하지만 불충분한 조항은 `PRESENT_BUT_DEFICIENT`로 표시하고, 법적 근거가 부족한 높은 문언 위험은 `HIGH_CANDIDATE`로 남긴다.
- PDF 내보내기는 텍스트 재추출 테스트로 UI 토큰과 처리되지 않은 Markdown 노출을 확인한다. 실제 모델(`gemma4:e4b`)·법령 API를 사용한 v2 계약 샘플 재검증에서 10개 쟁점을 유지했고 PDF 본문은 9쪽, 부록 포함 15쪽이었다. 명제·근거 후보 검증 통과율은 74.1%, 최종 상태는 `PARTIAL`과 `HUMAN_REVIEW_REQUIRED`이다. 마지막 관련성·조문 연결 보강은 이 실측 이후에 적용했으며 회귀 테스트로 확인했다. 상세 측정과 한계는 [v2 구현 점검](audit/contract-risk-v2-2026-09-25.md)에 적었다.

---

## 4. 분석 개선·분석 깊이·LLM 3모드 (2026-11-23)

**분석 품질 및 문서 준수 검증**: 쟁점-조문 및 첨부문서 조항 자동 연결(`statuteLinking`, 법령 조문 번호 오인 방지), 기준 법령 약칭·자치법규 해석(`findLawByName`), 판단이 한 건도 실행되지 않으면 의견서를 짜 맞추지 않고 원인을 안내(`noJudgmentFields`), 판단 유보를 "어떤 요건이 확인되면 어떤 결론"인 조건부 결론으로 계산(`conclusion.scenarios`), 의견서 첫머리 쟁점별 결론 요약, 문서 성격 식별(`documentProfile`), 사실이 부족한 긴 문서의 사실 보충 추출(`factTopUp`), 판례·해석례 재순위의 조사 제거·점수 분화.
- **문서 준수 판단(`verdictMode`)**: 계약서 외 일반 첨부문서 검토에서는 모델에 `COMPLIES` / `VIOLATES` / `NOT_ADDRESSED` / `UNCLEAR` 판단과 첨부문서 원문 인용(`quote`)을 요구한다(`application.js`, `resolveDocumentVerdict`). 원문 문장이 실제 첨부문서에 글자 그대로 존재(4자 이상)할 때만 준수·위반 판단을 인정하고, 법 조문 되풀이 등 미확인 인용은 `UNCLEAR`(사실 추가 확인 필요)로 강등한다. 결론은 `complianceConclusion`에서 `위반 소지(VIOLATION_RISK)` / `위반 사항 미발견(NO_VIOLATION_FOUND)` / `추가 확인 필요(NEEDS_FACTS)`로 계산한다.

**분석 수준(`BASIC` 기본분석 / `DEEP` 심화분석) 및 속도**: 목록 선별을 로컬 임베딩(`bge-m3`) 우선 처리(경계 후보만 LLM, `evidenceScreen`), 포섭 출력 축소(서술 260자·두 번째 이후 호출은 서술/반대 논리 생략), 근거 검증은 긴 근거에서 의미가 가까운 조각 4개로 제한, 추출 단계(S1·S3)에 별도 경량 모델 지정 가능(`REVIEW_EXTRACT_MODEL`, 기본 꺼짐), 쟁점 확정 즉시 진행 화면에 표시. 미착수: 수정안 묶음 생성(조문별 요건 사전 분해 스크립트는 `scripts/warmElements.js`로 제공).
- **기본분석(`BASIC`, UI 기본)**: 결론을 좌우하는 검증 요건만 판단하고(`selectJudgedElements`), 판단을 내린 요건마다 의미가 가까운 대표 근거 최대 2건·각 1조각만 원문 대조한다(`warrant.js`에서 미대조 항목은 `NOT_CHECKED`, UI에서는 `공식 출처 확인 · 내용 대조 전(SOURCE_ONLY)`으로 구분). 판례 유추·반대 논리·수정 조문은 제외하며 어떤 경우에도 '검토 완료'로 표시하지 않는다. 결과 상단 배너(`analysisDepthView.js`)에 검증 범위와 `심화분석 실행` 이어가기 버튼을 표시한다.
- **심화분석(`DEEP`, API 미지정 시 기본)**: 모든 요건·근거·판례 유추·반대 논리·수정 조문을 전체 검증한다. 기본분석 완료 후 3시간 이내 이어가기(`deepenReviewId`) 시 사실·쟁점·공식 근거를 재사용하고 판단·검증만 전체 실행한다(외부 LLM 모드는 전송 재승인을 위해 처음부터 실행).

**LLM 사용 방식(설정)**: 내부 LLM만 / 내부+외부 병용 / 외부 LLM만.
- 외부로 나가는 모든 호출은 `externalGate`를 지난다. 기본은 차단이며 승인은 비식별된 전송 내용의 해시에 묶인다. 승인된 범위에서도 호출마다 식별정보 후보가 남아 있으면 막는다.
- 비식별(`server/privacy/deidentify.js`): 주민번호·전화·이메일·계좌·주소·사업자번호·비밀정보와 직함이 붙은 이름, 사용자가 지정한 단어를 같은 값은 같은 표기로 바꾸고, 돌아온 답변은 서버가 원래 값으로 복원한다. 패턴 매칭은 익명화 보증이 아니므로 전송 전 확인 화면에서 사용자가 직접 확인한다.
- 외부만: 실행 때마다 `POST /api/law/privacy/preview`로 비식별 전송 내용을 확인·승인(`externalApprovalDigest`)해야 시작한다.
- 병용: 로컬 파이프라인이 끝나면 풀지 못한 쟁점(최대 3개)을 제안만 한다(`review.escalation`). 쟁점별로 `POST /api/law/escalation/preview` → 승인 → `POST /api/law/escalation/send`. 외부 모델은 같은 S4 단계를 다시 실행할 뿐이며 결론은 코드가 요건 판단으로 다시 계산하고, 답변의 근거 확인은 로컬 모델이 한다. 반영된 쟁점은 화면에 "외부 LLM 판단"으로 표시한다.
- 전송 기록: `CACHE_DIR/external-audit.jsonl`(시각·제공자·승인 방식·해시·분량·가린 항목 종류. 내용은 남기지 않는다). `GET /api/law/privacy/audit`.
- 외부 재검토용 중간 산출물은 서버 메모리에 3시간만 보관한다. 서버 재시작 뒤에는 검토를 다시 실행해야 한다.

**회귀 측정**: `test/benchmark/pipelineBaseline.js`가 판단 실행 쟁점 비율·쟁점-조문 연결·사실 수·정답셋 점수를 함께 기록하고, `node test/benchmark/compareRuns.js <이전.json> <이후.json>`으로 비교한다. 정답셋(`test/benchmark/gold/cases.json`)은 전문가 검수 전 초안이다(`expertReviewed: null`).

**배포·초기 설치 정비**: 신규 Windows PC에서 원클릭으로 환경을 구축·실행할 수 있도록 `.env.example`, `setup.bat`, `start.bat`을 제공한다(`run.bat`은 `start.bat`을 호출하도록 통합).
- `setup.bat`: Node.js 22+ 설치 확인·자동 설치, `npm` 패키지 설치, Ollama 설치 및 서비스 기동, 필수 모델(`gemma4:e2b`, `bge-m3`) 다운로드, 데이터 디렉토리 및 `.env` 초기화를 순차 수행한다(`--yes` 무인 모드 지원).
- `start.bat`: 실행 환경 점검 및 `.env` 기준 Ollama 서비스 자동 기동 후 Node.js 서버를 시작하고, `/health` 응답 확인 시 기본 웹 브라우저를 자동 실행한다.

---

## 4-1. 법령 분석 스킬 (2026-11-28)

검토 유형별 도메인 지식을 `skills/<id>/` 패키지(SKILL.md + JSON)로 분리했다. 색인과 작성 규칙은 [skills/skills.md](../skills/skills.md), 도입 근거·구현·실측은 [스킬 도입 보고](skills-implementation-plan-2026-11-28.md)에 있다.

- **구조**: `server/skills/`의 적재기(검증·정규식 컴파일·검수 규칙·내용 해시), 선택기(검토 유형·문서 성격·키워드), 문서 점검(문장·행 탐색 → 숫자 판정 → 닫힌 질문 YES/NO/UNCLEAR), 쟁점 보충, 검수 요건 트리, 조문 개정 감지(공식 본문 해시), 지식 카드 → 개정 후보.
- **파이프라인 연결**: 수집 단계 조문 씨앗, S1 `[쟁점 설정 방향]`, S0 직후 스킬 점검, S1 직후 쟁점 보충, S3 요건 트리, S4 판정 주입(주입한 요건은 모델에게 다시 묻지 않음), S7 사실·법리 질문, 의견서 `[적용 분석 스킬]` 표기, `review.reasoning.skills`·`skillSet` 기록.
- **안전장치**: 스킬은 법적 근거가 아니다. 위반 소지는 코드가 첨부문서에서 잘라 낸 원문 문장과 공식 조문으로만 성립하고 S6 근거 검증을 그대로 거친다. 판례 판단이 필요한 점검은 '검토 필요'까지만 간다. 조문 해시가 기록과 다르면 그 점검을 끈다. 스킬이 바뀌면 재검토가 저장된 쟁점 구조를 재사용하지 않는다.
- **적용 방식**: 기본 `auto`는 검수 기록이 있거나 기존 규칙을 옮긴 스킬만 반영한다. 현재 새로 쓴 스킬 6종은 모두 법률 전문가 검수 전(`shadow`)이라 기본값에서는 진단만 남긴다. 설정 ⚙ → 분석 스킬 → `검수 전 스킬도 적용`(또는 `REVIEW_SKILLS=apply`)으로 반영한다.
- **실측(사례 01 취업규칙, 기본분석, 로컬 gemma4:e2b, `apply`)**: 원문 인용으로 확인된 위반 소지 0/4(스킬 없음) → 4/4(3회 반복 모두), 시간 492초 → 205~360초, 대조 문서(06) 오탐 0건. 상세는 [스킬 도입 보고 E절](skills-implementation-plan-2026-11-28.md).
- **계약 규칙 이관**: `contractReview.js`·`verifiedRules.js`의 계약 규칙을 `skills/contract-services/contract.json`으로 옮겼다. 옮기기 전후 결과는 89건 비교에서 같았다.

---

## 5. 운영 원칙 및 유의사항

1. **공식 근거 우선**: 국가법령정보센터 공식 인증(`LAW_OC`)이 없는 경우 목업 데이터를 공식 근거로 승인하지 않으며, `UNAVAILABLE` 상태와 검토 제한 사항을 명시한다.
2. **조문 실존성 교차 검증**: LLM이 생성한 조문 인용은 수집된 공식 조문과 대조하여 미확인 인용은 `UNVERIFIED`로 표기하며, 임의의 다른 조문으로 치환하지 않는다.
3. **과거 시점 검토**: 사건 발생일 또는 계약 체결일 기준 시점을 지정한 경우, 해당 일자에 시행 중이던 법령 버전을 수집하여 검토하며 부칙·경과조치에 대한 별도 확인 필요성을 경고로 명시한다.
