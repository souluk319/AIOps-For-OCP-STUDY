# AIOps for OCP 메뉴별 기능 정의 및 교육자료

작성일: 2026-07-03  
대상 제품: KOMSCO AIOps for OpenShift Container Platform  
대상 화면: OpenShift Console 플러그인, AI Assistant 오버레이, 독립형 AIOps 관리 포털

## 1. 문서 목적

이 문서는 AIOps for OCP 교육, 시연, 운영자 온보딩, 제안 설명에 바로 사용할 수 있도록 메뉴별 기능을 정의한 자료이다. 단순 화면 설명이 아니라 각 메뉴가 어떤 운영 문제를 해결하는지, 어떤 데이터에서 판단을 만드는지, 교육 중 어떤 강점을 강조해야 하는지를 함께 정리한다.

교육자는 이 문서를 기반으로 다음을 설명할 수 있다.

- OpenShift 운영자가 AIOps 화면에서 어떤 순서로 문제를 발견하고 확인하는지
- AI Assistant가 기존 콘솔 화면 맥락과 클러스터 실시간 데이터를 어떻게 함께 사용하는지
- 읽기 전용 분석, 승인 기반 실행, 실험용 즉시 실행 모드가 어떻게 분리되는지
- 장애 조사, 증거 수집, 실행 기록, 감사 보고서가 하나의 흐름으로 연결되는지
- 고객에게 어필할 수 있는 보안, 감사, OpenShift 네이티브 통합, 운영 효율화 강점

## 2. 제품 한 줄 정의

AIOps for OCP는 OpenShift Console 안에서 클러스터 상태, 이벤트, 알림, 실행 기록, RCA, 보고서 생성을 연결하고, OpenShift Lightspeed와 Gateway를 통해 사용자 권한 기반의 AI 운영 분석과 승인 제어형 조치를 제공하는 운영 보조 플랫폼이다.

## 3. 핵심 강점 요약

### 3.1 OpenShift 네이티브 통합

- OpenShift Console Dynamic Plugin으로 동작해 별도 운영 도구로 이동하지 않고 콘솔 안에서 바로 사용한다.
- ConsolePlugin proxy의 `UserToken` 전달 구조를 사용해 현재 콘솔 사용자의 권한 범위를 유지한다.
- Admin perspective의 좌측 메뉴에 `AIOps` 섹션을 제공하고, 전역 AI Assistant 오버레이를 콘솔 전체에서 사용할 수 있다.
- OpenShift Lightspeed와 연계해 알림, 이벤트, Pod, Node, 리소스, 메트릭, 로그 등 실시간 관측을 사용자 권한 기준으로 수행한다.

### 3.2 운영자 관점의 즉시성

- 대시보드에서 클러스터 건강도, 노드 Ready 상태, Operator 이슈, AIOps 기록을 한눈에 확인한다.
- 이슈 큐, 이벤트 인박스, 서비스 영향 지도, RCA 센터가 서로 연결되어 장애 탐색 시간을 줄인다.
- AI Assistant는 현재 콘솔 경로, 네임스페이스, 리소스 종류, 리소스 이름을 page context로 읽어 질문의 대상 범위를 좁힌다.
- 이미지 첨부, 코드 블록 복사, 표 렌더링, 진행 타임라인 등 실제 운영 대화에 필요한 편의 기능을 갖춘다.

### 3.3 안전한 실행 경계

- 기본 관측은 OpenShift Lightspeed가 담당하고, Gateway는 토큰 경계, 검증, 민감정보 제거, 스트림 정규화, 감사 이벤트를 담당한다.
- 실행 기능은 `읽기 전용`, `실행 가능`, `실험 무제한` 모드로 분리되어 교육 시 위험 수준을 명확히 설명할 수 있다.
- 변경 조치는 일반 명령 실행이 아니라 typed action으로 제한한다.
- 지원되는 조치 예시는 Deployment scale, rollout restart, rollback, HPA min/max 변경, controller-owned unhealthy Pod eviction이다.
- 승인 실행 흐름은 `ActionProposal -> SealedActionPlan -> ApprovalDecision -> ExecutionRecord`로 추적된다.

### 3.4 감사와 증거 중심 설계

- 실행 기록과 감사 기록을 메뉴로 분리해 운영 담당자, 승인자, 감사 담당자가 같은 근거를 공유할 수 있다.
- Gateway 요청, 증거 수집, 승인, 변경 실행, 결과 검증이 감사 원장과 보고서 산출물로 연결된다.
- RCA 센터는 이슈, 원인 후보, 증거 패키지, 의존성 경로, 런북 게이트, 명령 묶음을 하나의 케이스로 구성한다.
- 보고서 메뉴는 일일 운영 브리핑, RCA 증거 패키지, 월간 용량 리포트를 HTML/PDF 형태로 생성할 수 있는 구조를 제공한다.

### 3.5 교육과 시연 친화성

- 포털은 Gateway 연결이 없을 때도 검토 가능한 데모 데이터를 표시하도록 설계되어 있다.
- 실행 기록 화면에는 실제 기록이 없을 때 샘플 재생 모드가 있어 승인/실행 라이프사이클을 교육하기 좋다.
- RCA, 위키, 보고서 메뉴는 샘플 데이터와 실제 연동 구조를 함께 보여주므로 PoC, 데모, 운영자 교육에 모두 활용할 수 있다.

## 4. 전체 화면 구성

### 4.1 OpenShift Console 플러그인

OpenShift Console의 Admin perspective에 `AIOps` 섹션이 추가된다.

| 메뉴 | 경로 | 주 목적 |
| --- | --- | --- |
| Dashboard | `/aiops` | 클러스터 건강도와 최근 AIOps 기록 요약 |
| 감사 | `/aiops/audit` | Gateway 감사 레코드 조회 |
| 실행 기록 | `/aiops/executions` | 승인 및 실행 라이프사이클 기록 조회 |
| 정책 | `/aiops/policy` | Diagnostics, Mutations, Action Executor, Ledger 등 정책 상태 확인 |
| AI Assistant 오버레이 | 콘솔 전역 | 현재 화면 맥락 기반 AI 운영 대화와 승인 실행 |

### 4.2 독립형 AIOps 관리 포털

별도 React SPA 포털은 `MONITORING`과 `OPERATIONS` 그룹으로 구성된다.

| 그룹 | 메뉴 | 주 목적 |
| --- | --- | --- |
| MONITORING | 대시보드 | 운영 상태, 이슈 큐, 리소스, 알림, 활동 타임라인 통합 |
| MONITORING | 실행 기록 | 감사 가능한 승인/실행 원장과 제어 게이트 표시 |
| MONITORING | RCA 센터 | 이슈별 원인 분석, 증거 패키지, 런북 게이트 구성 |
| MONITORING | 서비스 맵 | 리소스 관계도와 영향 경로 추적 |
| MONITORING | 클러스터 리소스 | 리소스 인벤토리, 상태 필터, 그룹 분포 확인 |
| MONITORING | 알림 & 이벤트 | 이벤트 그룹화, 원본 이벤트, 연결 이슈 확인 |
| OPERATIONS | 위키 문서 관리 | 운영 런북/RAG 문서 관리와 검색 테스트 |
| OPERATIONS | 보고서 | 운영 브리핑, RCA 패키지, 용량 리포트 생성 |
| OPERATIONS | 설정 | Gateway 연결, 정책, 알림, 데이터 보존 상태 확인 |

## 5. 공통 데이터 원천

### 5.1 Gateway API

주요 화면은 Gateway에서 제공하는 API를 사용한다.

| API | 사용 화면 | 설명 |
| --- | --- | --- |
| `GET /v1/cluster/summary` | 대시보드, 리소스, 서비스 맵, 보고서, Assistant | 클러스터 건강도, 노드, Operator, 리소스, 버전 정보 |
| `GET /v1/aiops/status` | 실행 기록, 정책, Assistant, 포털 전반 | capabilities와 action/audit/diagnostic records |
| `GET /v1/aiops/events` | 알림 & 이벤트, 대시보드 활동 | 이벤트 피드와 이벤트 인박스 데이터 |
| `POST /v1/chat/stream` | AI Assistant | SSE 기반 AI 응답, 도구 호출, 진행 이벤트 |
| `POST /v1/actions/*` | Assistant, 실행 기록 | 제안, 계획, 승인, 실행 lifecycle |
| `GET /v1/evidence`, `GET /v1/workflows/{run_id}` | RCA/감사 확장 | 증거와 workflow 상태 |
| `GET/POST /v1/diagnostics/*` | 진단 확장 | host diagnostics collector registry 및 request |

### 5.2 OpenShift Lightspeed 역할

OpenShift Lightspeed는 실시간 클러스터 관측의 주체이다. 도구 범위는 alerts, events, metrics, pods, nodes, resources, helm, configuration을 포함하며, 기본 방향은 사용자 토큰 범위의 읽기 전용 관측이다.

교육 메시지:

- "AI가 클러스터 상태를 상상해서 답하는 구조가 아니라, OpenShift Lightspeed MCP 도구로 확인한 증거를 기반으로 답합니다."
- "Gateway는 모델이 직접 보안 경계를 넘지 않도록 요청 검증, 민감정보 제거, 감사 이벤트, 스트리밍 정규화를 담당합니다."

### 5.3 샘플 데이터와 실제 데이터 구분

포털의 일부 메뉴는 Gateway가 비어 있거나 연결되지 않은 상황에서도 교육과 디자인 검토가 가능하도록 샘플 데이터를 표시한다.

| 영역 | 현재 동작 |
| --- | --- |
| 포털 실행 기록 | 실제 기록이 0건이면 샘플 재생 모드 표시 가능 |
| 포털 RCA 센터 | live queue가 없으면 샘플 RCA queue 사용 |
| 위키 문서 관리 | 샘플 문서 라이브러리와 업로드 UI 중심 |
| 보고서 | 현재 summary/status 기반 생성, 샘플 report template 포함 |
| 설정 | BE 저장 없는 로컬 화면 설정/시뮬레이션 UI |

교육 시에는 "현재 구현된 실시간 연동"과 "제품 확장을 보여주는 UI/시뮬레이션"을 반드시 구분한다.

## 6. OpenShift Console 플러그인 메뉴

## 6.1 Dashboard

### 목적

OpenShift Console 안에서 AIOps 상태를 가장 짧은 시간 안에 파악하는 첫 화면이다. 클러스터 건강도, 노드 준비 상태, Operator 이슈, 감사/실행 기록 수를 요약하고 최근 실행 기록과 최근 감사 기록을 함께 보여준다.

### 주요 사용자

- OpenShift 운영자
- 플랫폼 SRE
- 장애 접수 담당자
- 운영 관리자

### 화면 구성

| 영역 | 기능 |
| --- | --- |
| 페이지 헤더 | `KOMSCO AIOps`, `AIOps Dashboard`, 새로고침 버튼 |
| KPI 영역 | Health score, Ready nodes, Operator issues, Audit records, Action records |
| 최근 실행 기록 | ActionProposal, SealedActionPlan, ApprovalDecision, ExecutionRecord 중 최근 5건 |
| 최근 감사 | Gateway 감사 기록 중 최근 5건 |
| 오류/로딩 상태 | Gateway API 요청 실패 메시지와 로딩 스피너 |

### 표시 데이터

- `healthScore`: 클러스터 건강 점수
- `nodes.ready / nodes.total`: Ready 노드 수와 전체 노드 수
- `operators.issues.length`: Operator 이슈 수
- `auditRecords.length`: 감사 기록 수
- action records 총합: action proposals, sealed plans, approvals, executions

### 대표 사용 흐름

1. 운영자가 Console에 접속해 `AIOps > Dashboard`를 연다.
2. Health score와 Ready nodes를 확인해 전체 상태를 판단한다.
3. Operator issues가 0보다 크면 Operator 이슈 여부를 우선 확인한다.
4. Action records가 있으면 최근 승인/실행 흐름을 확인한다.
5. Audit records가 있으면 Gateway 요청/실행 이벤트의 최근 흐름을 확인한다.

### 교육 포인트

- Dashboard는 세부 분석 화면이 아니라 "현재 위험 신호가 있는지"를 보는 관제 시작점이다.
- 운영자는 Dashboard에서 이상 신호를 보고 AI Assistant, 감사, 실행 기록, 포털 RCA로 이동할 수 있다.
- 단순 health 점수뿐 아니라 감사/실행 기록을 같이 보여주는 점이 일반 모니터링 대시보드와 다르다.

### 강점 어필

- OpenShift Console 안에서 AIOps 요약을 바로 확인하므로 운영자가 별도 포털을 찾지 않아도 된다.
- 클러스터 상태와 AI 조치 이력을 같은 화면에서 연결해 "지금 상태"와 "최근 조치"를 함께 파악한다.
- 새로고침 기반의 명확한 데이터 갱신으로 교육 중 라이브 상태 변화를 설명하기 쉽다.

## 6.2 감사

### 목적

Gateway가 남긴 감사 레코드를 OpenShift Console 안에서 확인한다. 어떤 요청이 들어왔고, 어떤 run/request/action 흐름으로 기록되었는지를 운영자 권한 안에서 조회하는 화면이다.

### 화면 구성

| 영역 | 기능 |
| --- | --- |
| 페이지 헤더 | `감사 기록`, 새로고침 |
| 최근 Gateway 감사 레코드 | 시간, 이름, Action, Run 표시 |
| Empty state | 조회 가능한 감사 기록이 없을 때 안내 |

### 표시 데이터

- `metadata.createdAt`: 기록 생성 시각
- `metadata.name`: 감사 record 이름
- `spec.action`: 수행된 Gateway action
- `spec.runId` 또는 `spec.requestId`: 관련 실행/요청 식별자

### 대표 사용 흐름

1. 운영자가 AI Assistant 또는 Gateway 요청 이후 감사 메뉴를 연다.
2. 요청 접수, 증거 수집, 승인 기록, 실행 완료/실패 등의 흐름을 확인한다.
3. 감사 ID 또는 run ID를 기준으로 장애 보고서나 실행 기록과 연결한다.

### 교육 포인트

- 감사 메뉴는 AI 답변 자체보다 "시스템이 어떤 운영 이벤트를 기록했는가"를 보여준다.
- 운영자는 장애 처리 이후 감사 기록을 통해 누가, 언제, 어떤 요청을 했는지 설명할 수 있다.
- 향후 외부 감사나 내부 통제와 연결될 수 있는 근거 화면이다.

### 강점 어필

- AI 운영 도구에서 흔히 부족한 "감사 가능성"을 기본 메뉴로 노출한다.
- Gateway 이벤트를 화면으로 추적하므로 운영 절차의 투명성을 높인다.
- 감사 담당자와 운영자가 같은 기록을 기준으로 대화할 수 있다.

## 6.3 실행 기록

### 목적

승인과 실행의 전체 lifecycle을 기록 단위로 확인한다. 자연어 요청이 실제 조치로 이어질 때 어떤 제안, 계획, 승인, 실행 단계를 거쳤는지 확인하는 메뉴이다.

### 화면 구성

| 영역 | 기능 |
| --- | --- |
| 페이지 헤더 | `실행 기록`, 새로고침 |
| 승인·실행 라이프사이클 테이블 | 시간, 이름, 상태, 대상 |
| Empty state | 최근 승인 또는 실행 기록이 없을 때 안내 |

### 표시 데이터

실행 기록은 다음 record를 합쳐 보여준다.

- `ActionProposal`: 실행 후보 제안
- `SealedActionPlan`: 승인 가능한 형태로 봉인된 계획
- `ApprovalDecision`: 승인 또는 거절 결정
- `ExecutionRecord`: 실제 실행 결과

### 대표 사용 흐름

1. 사용자가 AI Assistant에서 조치 후보를 생성한다.
2. 실행 기록 메뉴에서 proposal이 생성되었는지 확인한다.
3. plan, approval, execution record가 순차적으로 쌓이는지 확인한다.
4. 대상 리소스가 올바른 namespace/name인지 검증한다.

### 교육 포인트

- AI가 곧바로 클러스터를 바꾸는 것이 아니라 단계형 workflow를 거친다는 점을 강조한다.
- record의 대상 표시를 통해 잘못된 대상 변경을 방지하는 운영 습관을 설명한다.
- 실행 실패도 record로 남아야 운영자가 원인과 책임 경계를 파악할 수 있다.

### 강점 어필

- 운영 변경을 대화 기반으로 시작하더라도 최종 이력은 구조화된 실행 record로 남는다.
- 승인자, 운영자, 감사자가 같은 lifecycle을 볼 수 있다.
- 실행 가능 모드와 감사 원장을 결합해 엔터프라이즈 운영 통제에 적합하다.

## 6.4 정책

### 목적

AIOps runtime의 현재 보안/실행 capability를 한눈에 확인한다. 어떤 기능이 켜져 있고, 어떤 실행 경계가 적용되는지 보여주는 메뉴이다.

### 화면 구성

| 영역 | 기능 |
| --- | --- |
| KPI 영역 | Diagnostics, Mutations, Action Executor, Unrestricted, Ledger 상태 |
| 현재 정책 상태 | 실험 무제한 모드, 승인·실행 경로, 감사 기록 설명 |

### 표시 데이터

- `diagnosticsEnabled`: 진단 증거 수집 활성화 여부
- `mutationsEnabled`: 변경 실행 허용 여부
- `actionExecutorConfigured`: Action Executor 연결 여부
- `unrestrictedCommandsEnabled`: 실험용 자연어/명령 즉시 실행 여부
- `recordStoreEnabled`: 감사/실행 원장 저장 여부

### 대표 사용 흐름

1. PoC 또는 운영 환경에서 정책 메뉴를 연다.
2. 현재 환경이 읽기 전용인지, 실행 가능한지, 실험 모드인지 확인한다.
3. Action Executor와 Ledger 상태를 확인해 실행/감사 가능 여부를 판단한다.
4. 교육자는 모드별 위험도와 운영 정책을 설명한다.

### 교육 포인트

- 정책 화면은 기능 소개보다 "현재 이 환경에서 어디까지 가능한가"를 알려주는 안전판이다.
- `Unrestricted`는 실험/랩 환경용으로 설명하고 운영 환경 기본값과 구분한다.
- `Mutations OFF`는 결함이 아니라 읽기 전용 안전 모드로 설명해야 한다.

### 강점 어필

- 실행 권한과 감사 저장 상태를 숨기지 않고 운영자에게 명확히 보여준다.
- 보안 담당자가 제품의 실행 경계를 검토하기 쉽다.
- 교육 중 환경 설정 차이로 인한 혼동을 줄인다.

## 7. AI Assistant 오버레이

## 7.1 목적

OpenShift Console 전체에서 사용할 수 있는 AI 운영 보조 도구이다. 현재 콘솔 화면 맥락, 클러스터 요약, AIOps 실행 상태, 사용자 질문, 이미지 첨부를 함께 사용해 분석과 조치 흐름을 지원한다.

## 7.2 주요 기능

### 전역 실행

- Console context provider를 통해 콘솔 전역 오버레이로 실행된다.
- 사용자는 어느 콘솔 화면에서든 Assistant를 열 수 있다.
- 패널형과 전체화면 모드를 지원한다.

### Quick Prompt

| 버튼 | 프롬프트 목적 |
| --- | --- |
| Node 상태 | 현재 클러스터 노드 상태와 이상 징후 요약 |
| 최근 경고 | 최근 OpenShift 경고와 우선 확인 항목 정리 |
| 조치 절차 | 현재 화면 기준의 안전한 확인 절차 제안 |
| 승인 실행 | 가능한 AIOps 조치 후보, 승인 필요 여부, 실행 전 검증 조건 정리 |

### 화면 맥락 수집

Assistant는 브라우저의 현재 path를 분석해 page context를 만든다.

| Context | 설명 |
| --- | --- |
| `pathname`, `href` | 현재 콘솔 URL |
| `namespace` | `/ns/{namespace}` 경로에서 추출 |
| `clusterScope` | cluster scoped resource 화면 여부 |
| `resourceList` | pods, deployments, services 등 route segment |
| `resourceKind` | route segment를 Kubernetes kind로 매핑 |
| `resourceName` | 상세 화면의 리소스 이름 |
| `perspective` | catalog/topology/monitoring 등 context |

교육 메시지:

- "어떤 Deployment 화면에서 `재시작해줘`라고 말하면 Assistant가 현재 화면의 namespace와 resourceName을 context로 사용할 수 있습니다."
- "대상이 불명확한 변경 요청은 임의로 실행하지 않고 대상 정보 요청 또는 안전 중단으로 처리합니다."

### 이미지 첨부

지원 기능:

- PNG, JPEG, GIF, WebP 이미지 첨부
- 최대 4개 첨부
- 파일당 최대 2MB
- 전체 최대 6MB
- 첨부 미리보기와 확대 보기
- Gateway 측 MIME type, 크기, 중복 ID 검증
- 선택적으로 vision preprocessing 후 Lightspeed에는 요약 텍스트와 파일 메타데이터 전달

교육 활용:

- 콘솔 오류 화면, 이벤트 캡처, 그래프 이미지를 첨부해 "이 화면 분석해줘" 시나리오를 보여줄 수 있다.
- 현재 OLS가 raw image를 직접 받지 못하는 경우에도 Gateway가 안전하게 요약 텍스트를 연결할 수 있음을 설명한다.

### 스트리밍 응답과 진행 타임라인

Assistant는 SSE stream을 받아 응답을 실시간으로 렌더링한다.

표시 가능한 event:

- `run_status`: 실행 시작, 대기, 완료, 실패 상태
- `tool_call`: 도구 호출 시작
- `tool_result`: 도구 결과
- `text`: 본문 답변
- `end`: 응답 종료
- `error`: 오류

진행 타임라인은 다음 흐름을 사용자에게 보여준다.

1. Console UserToken과 요청 본문 확인
2. 이미지 첨부 검증
3. Gateway가 OLS streaming endpoint로 요청 전달
4. Lightspeed가 UserToken 기준으로 질의 처리
5. MCP 도구 호출과 결과 수집
6. 답변 본문 스트리밍
7. 완료 또는 실패 상태 표시

교육 메시지:

- "AI가 멈춘 것처럼 보이지 않도록 현재 어떤 도구를 호출하고 있는지 진행 타임라인으로 보여줍니다."
- "raw tool telemetry가 답변 본문에 섞이지 않고 구조화된 진행 이벤트로 분리됩니다."

### 응답 렌더링 편의 기능

- Markdown heading, bullet, ordered list 렌더링
- 표 렌더링
- URL 및 Markdown link 렌더링
- code block 표시
- 명령 복사 버튼
- inline code 강조
- 답변 복사
- 첨부 이미지 preview

### Insight Rail

Assistant 오른쪽 rail은 현재 운영 context를 요약한다.

| 영역 | 표시 항목 |
| --- | --- |
| Cluster health | health score, 마지막 갱신, health bar |
| 노드 상태 | 노드명, 역할, kubelet version, CPU/메모리 또는 pressure |
| 클러스터 상태 | Operator available/degraded/progressing, channel, update signal, metrics |
| Operator 이슈 | 이슈 Operator, reason/message |
| AIOps 실행 상태 | Diagnostics, Mutations, UI 모드, Unrestricted, Ledger |
| 최근 진단 | DiagnosticRequest records |
| 승인·실행 | Proposal/Plan/Approval/Execution records와 버튼 |

### 실행 모드

| 모드 | 설명 | 교육 시 강조점 |
| --- | --- | --- |
| 읽기 전용 | 조치 계획과 실행 차단 | 운영 기본 안전 모드 |
| 실행 가능 | 승인 후 실제 조치 실행 | Action Executor와 approval 필요 |
| 실험 무제한 | 지원되는 자연어 조치와 `/exec`를 즉시 실행 | 로컬 랩/실험 환경 전용 |

### 승인·실행 액션

Assistant rail에서 record 종류에 따라 버튼을 제공한다.

| Record | 가능한 액션 |
| --- | --- |
| ActionProposal | 계획 생성 |
| SealedActionPlan | 승인 |
| ApprovalDecision approved | 실행 |
| 이미 승인/실행된 record | 중복 액션 숨김 |

실행 버튼은 다음 조건에서 비활성화된다.

- Gateway Action Executor 미구성
- UI 모드가 읽기 전용
- plan digest 없음
- 연결된 plan 없음
- 이미 승인 또는 실행 완료

## 7.3 대표 교육 시나리오

### 시나리오 A: 현재 노드 상태 확인

1. Assistant를 연다.
2. `Node 상태` quick prompt를 누른다.
3. Insight Rail의 Ready node 수와 본문 요약을 비교한다.
4. 진행 타임라인에서 어떤 도구가 호출되었는지 확인한다.

강조점:

- 운영자는 질문을 직접 작성하지 않아도 표준 확인 prompt를 사용할 수 있다.
- 클러스터 요약과 AI 답변이 같은 데이터 원천을 기준으로 연결된다.

### 시나리오 B: Deployment 화면 기준 조치 계획

1. OpenShift Console에서 특정 Deployment 상세 화면으로 이동한다.
2. Assistant에 `이 대상 재시작 가능한지 조치 절차 알려줘`라고 입력한다.
3. Assistant가 page context를 포함해 대상 namespace/resource를 파악한다.
4. 읽기 전용 모드라면 실행 대신 안전한 계획과 확인 명령을 제안한다.
5. 실행 가능 모드라면 proposal/plan/approval/execution 흐름을 설명한다.

강조점:

- 화면 context 기반이므로 사용자 입력 부담이 줄어든다.
- 대상이 불명확한 요청을 임의 실행하지 않는 점이 안전성의 핵심이다.

### 시나리오 C: 승인 기반 실행

1. 실행 가능 또는 실험 환경에서 자연어 조치 요청을 입력한다.
2. ActionProposal이 생성되는 것을 확인한다.
3. SealedActionPlan 생성, 승인, 실행 버튼을 순서대로 설명한다.
4. 실행 기록 메뉴에서 lifecycle이 남는지 확인한다.

강조점:

- 자연어 조치를 typed action으로 변환한다.
- plan digest와 approval record가 변경 실행의 통제 지점이다.
- 실행 후 검증 결과와 ExecutionRecord가 감사 추적의 근거가 된다.

## 7.4 강점 어필

- 콘솔 내장형 AI라 운영자가 화면을 떠나지 않는다.
- 사용자 권한 기반으로 관측해 과도한 권한 상승을 피한다.
- 진행 타임라인으로 AI 내부 동작을 운영자가 이해할 수 있다.
- 읽기 전용/실행 가능/실험 무제한 모드가 분리되어 보안 정책과 시연 목적을 모두 만족한다.
- AI 답변, 실시간 증거, 승인 실행, 감사 기록을 하나의 UX로 연결한다.

## 8. 독립형 AIOps 관리 포털 메뉴

## 8.1 대시보드

### 목적

운영 현황을 통합적으로 보여주는 관제형 첫 화면이다. 클러스터 건강도, 즉시 확인 이슈, 노드 상태, Operator 이슈, AIOps 기록, 리소스 영향 지도, 이슈 큐, 알림, 리소스 테이블, 활동 타임라인을 한 화면에서 제공한다.

### 화면 구성

| 영역 | 기능 |
| --- | --- |
| 운영 대시보드 hero | 시스템 정상률, 최근 업데이트, OpenShift version |
| KPI cards | 즉시 확인, 비정상 노드, 오퍼레이터 이슈, AIOps 기록 |
| 리소스 패널 | 파드, 디플로이먼트, 노드 검색과 상세 metric |
| 서비스 영향 지도 | topology preview와 지도 확대 |
| 이슈 큐 | 전체/위험/주의 탭, 이슈 상세 열기 |
| 알림 | 최근 알림 목록과 전체 알림 이동 |
| 이슈 요약 | 주요 신호와 확인 기준 |
| 클러스터 리소스 테이블 | 상태별 필터, 검색, 페이지당 표시 수, pagination |
| AIOps 활동 타임라인 | 이벤트, 대상, 상세, 상태 |

### 주요 데이터

- Cluster summary
- AIOps runtime status
- AIOps events
- derived queues, alerts, endpoints, activities

### 대표 사용 흐름

1. 운영자가 포털에 접속한다.
2. Health score와 KPI cards로 위험 상태를 파악한다.
3. `이슈 큐`에서 위험/주의 항목을 필터링한다.
4. 이슈 상세를 열거나 RCA 센터로 이동한다.
5. 리소스 테이블에서 관련 namespace/resource를 검색한다.
6. 활동 타임라인으로 최근 Gateway/AIOps 이벤트를 확인한다.

### 교육 포인트

- Dashboard는 "상황 인지" 화면이다.
- 장애 분석은 Dashboard에서 RCA, 서비스 맵, 알림 & 이벤트, 실행 기록으로 자연스럽게 이어진다.
- 검색, 탭, pagination이 있어 운영자가 많은 리소스에서도 빠르게 대상을 찾을 수 있다.

### 강점 어필

- 단일 health score에 머물지 않고 리소스, 알림, 이슈, 실행 기록을 모두 연결한다.
- 이벤트와 리소스 상태를 운영자가 직접 drill-down할 수 있다.
- Gateway 연결 장애 시에도 마지막 스냅샷/샘플 데이터로 교육과 검토가 가능하다.

## 8.2 실행 기록

### 목적

운영 변경 및 AI 조치 흐름을 감사 가능한 operation ledger로 보여준다. 실제 Gateway record가 없으면 샘플 재생 모드로 승인/실행 lifecycle을 교육할 수 있다.

### 화면 구성

| 영역 | 기능 |
| --- | --- |
| 데이터 소스 strip | 샘플 재생 또는 실시간 Gateway 여부, 실제 기록 수, 표시 이벤트 수 |
| 액션 버튼 | 게이트웨이 이벤트 이동, 감사 번들 export, 샘플 표시 toggle |
| 실행 overview | run ID, 이벤트 수, 제안/승인/변경 실행/감사 기록 수 |
| 실행 추적 | 단계별 trace row, 선택 이벤트 |
| 실행 제어 게이트 | 변경 게이트, 승인 봉인, 조치 실행기, 진단 수집, 기록 원장 상태 |
| 선택된 이벤트 | 단계, 대상, 게이트, 결과, 증거, 감사 ID |
| 감사 원장 | 전체/승인/변경 실행/게이트웨이/증거 필터 |

### 주요 record 분류

| 분류 | 의미 |
| --- | --- |
| proposal | 조치 제안 |
| approval | 승인 또는 봉인 계획 |
| mutation | 실제 변경 실행 |
| gateway | Gateway 요청/접수 |
| evidence | 증거 수집 |

### 대표 사용 흐름

1. 실행 기록 메뉴를 연다.
2. 데이터 소스가 live인지 synthetic replay인지 확인한다.
3. 실행 overview에서 run 단위 요약을 확인한다.
4. 실행 추적에서 특정 단계를 선택한다.
5. 오른쪽 제어 게이트와 선택 이벤트 상세를 확인한다.
6. 감사 원장에서 필터별 기록을 검토한다.
7. 감사 번들을 JSON으로 내보낸다.

### 교육 포인트

- 샘플 재생 모드는 실제 클러스터 변경 기록이 아니므로 교육용임을 먼저 설명한다.
- 실제 record가 들어오면 live-gateway 모드로 같은 화면에서 보여준다.
- 실행 제어 게이트는 "현재 환경에서 실행 가능한가"를 판단하는 핵심 영역이다.

### 강점 어필

- AI 운영 도구의 실행 과정을 감시 가능한 원장으로 전환한다.
- 감사 번들 export로 외부 보고, 내부 감사, 장애 리뷰에 활용할 수 있다.
- 실행 가능 여부와 감사 저장 상태를 같은 화면에서 확인한다.

## 8.3 RCA 센터

### 목적

장애 후보를 케이스 단위로 분석하고, 원인 후보, 증거 패키지, 영향 경로, 런북 게이트, 명령 묶음, 감사 타임라인을 통합 제공한다.

### 화면 구성

| 영역 | 기능 |
| --- | --- |
| RCA case header | case ID, 제목, finding, 주요 metric, 상태 |
| 조사 큐 | workload/platform/infra/aiops/other 그룹별 이슈 |
| 원인 분석 캔버스 | 주요 finding 카드 |
| 증거 패키지 | 출처, 필드, 값, 상태, collector, freshness, command |
| 의존성 추적 | 클러스터 업데이트 또는 워크로드 런타임 경로 |
| 런북 게이트 | 순서별 확인 단계, command, status, gate |
| RCA 명령 묶음 | 관련 `oc` 명령 preview와 복사 |
| 감사 / 타임라인 | 케이스의 시간 흐름 |

### 지원하는 대표 케이스

- 클러스터 업데이트 차단
- API 응답 지연 조사
- 워커 노드 DiskPressure
- Pod readiness 저하
- Deployment/ReplicaSet 가용성 변화
- AIOps record 기반 조치 검토

### 액션

| 액션 | 설명 |
| --- | --- |
| `oc 묶음` | 케이스 관련 확인 명령 전체 복사 |
| `원본 증거` | evidence store 연동 후 원본 증거 열기 예정 |
| `RCA 보고서` | RCA bundle JSON 생성 |
| `이슈 원본` | 대시보드 이슈 상세 drawer 열기 |
| `변경 요청 생성` | 변경 요청 초안 생성 UI 시뮬레이션 |
| `실행 기록` | 실행 기록 메뉴로 이동 |

### 대표 사용 흐름

1. Dashboard 또는 알림 메뉴에서 이슈를 선택한다.
2. RCA 센터에서 조사 큐의 대상 케이스를 선택한다.
3. Case header에서 영향도와 상태를 확인한다.
4. 원인 분석 캔버스에서 주요 원인 후보를 비교한다.
5. 증거 패키지에서 어떤 API/명령/collector 결과가 근거인지 확인한다.
6. 의존성 추적에서 영향 경로를 본다.
7. 런북 게이트의 command를 복사해 운영 절차에 따라 검증한다.
8. 필요 시 RCA bundle 또는 보고서를 생성한다.

### 교육 포인트

- RCA 센터는 "AI 답변 한 줄"이 아니라 증거 중심 조사 워크벤치이다.
- Primary signal과 derived signal을 분리해 근본 원인과 파생 현상을 구분한다.
- 확인 명령을 보여주되 자동 실행하지 않는 구조가 안전한 운영 교육에 적합하다.

### 강점 어필

- 이슈 큐에서 증거, 명령, 보고서까지 이어지는 end-to-end 장애 분석 경험을 제공한다.
- 감사 제출용 증거 패키지 구성에 유리하다.
- 운영자 숙련도 차이를 줄이고 표준 런북 기반 분석을 유도한다.

## 8.4 서비스 맵

### 목적

클러스터 리소스 간 관계를 topology로 보여주고, 선택한 리소스의 영향 경로와 다음 확인 항목을 제안한다.

### 화면 구성

| 영역 | 기능 |
| --- | --- |
| Control strip | 클러스터명, snapshot, Gateway 상태, OCP version, 활성 신호 |
| 필터 버튼 | 영향만, 전체 관계, 트래픽, 소유 관계, 런타임, 관계 라벨 |
| 리소스 관계도 | ClusterTopologyMap, node 선택 |
| 선택 경로 요약 | trace path, finding, signals, 다음 확인 |
| oc 명령 | 선택 node에 대한 command bundle 보기/복사 |
| 영향 후보 | Primary/Derived issue rows |
| 정상 의존성 | 영향에서 배제된 dependency 요약 |

### 관계 모드

| 모드 | 설명 |
| --- | --- |
| 전체 관계 | 모든 주요 edge 표시 |
| 트래픽 | Route/Service/Endpoint 등 traffic 흐름 중심 |
| 소유 관계 | Deployment/ReplicaSet/Pod 등 ownerRef 흐름 중심 |
| 런타임 | Pod/Node/PVC 등 실행 환경 dependency 중심 |

### 대표 사용 흐름

1. 서비스 맵 메뉴를 연다.
2. `영향만` 토글로 이슈가 있는 리소스 중심으로 좁힌다.
3. 관계 모드를 `소유 관계` 또는 `런타임`으로 바꿔 원인 계층을 확인한다.
4. 특정 node를 선택한다.
5. 선택 경로 요약에서 다음 확인 항목을 본다.
6. 필요한 `oc` 명령을 복사하거나 RCA 센터로 이동한다.

### 교육 포인트

- 서비스 맵은 "어디가 직접 문제인지"와 "어디가 파생 영향인지"를 분리하는 화면이다.
- 노드 pressure, PVC, Pod readiness, controller availability의 관계를 시각적으로 설명하기 좋다.
- edge label과 관계 모드로 초보자도 Kubernetes resource relationship을 이해할 수 있다.

### 강점 어필

- 텍스트 로그만으로는 놓치기 쉬운 의존성 경로를 시각화한다.
- RCA 센터와 연결되어 분석과 명령 확인 흐름이 자연스럽다.
- 영향 없는 의존성을 배제 근거로 표시해 불필요한 조사 시간을 줄인다.

## 8.5 클러스터 리소스

### 목적

클러스터 리소스 목록과 상태를 인벤토리 형태로 조회한다. 대시보드의 리소스 테이블을 독립 메뉴로 확장해 검색, 필터, pagination, 그룹 분포를 제공한다.

### 화면 구성

| 영역 | 기능 |
| --- | --- |
| KPI cards | 위험 리소스, 전체 리소스, 노드 상태, 리소스 이슈 |
| 클러스터 리소스 테이블 | 이름, 유형, 그룹, 상태, CPU, 메모리, 응답시간, 최근 이벤트 |
| 필터 | 전체/정상/주의/위험 |
| 검색 | 리소스명, 유형, 그룹, path 검색 |
| pagination | 페이지당 10/25/50, 이전/다음 |
| 리소스 그룹 분포 | resource kind별 ready/total/score와 meter |

### 대표 사용 흐름

1. `클러스터 리소스` 메뉴를 연다.
2. 위험 또는 주의 탭으로 상태를 좁힌다.
3. namespace, resource name, resource type으로 검색한다.
4. CPU/메모리/최근 이벤트를 보고 문제 후보를 찾는다.
5. 그룹 분포에서 어떤 kind에 issue가 몰려 있는지 확인한다.

### 교육 포인트

- 운영자는 알림이 없어도 resource inventory에서 이상 리소스를 찾을 수 있다.
- 상태 필터와 검색을 조합해 많은 리소스 환경에서도 빠르게 탐색할 수 있다.
- resource group distribution은 경영/운영 리포트용 요약으로도 활용 가능하다.

### 강점 어필

- 클러스터 상태를 특정 alert 중심이 아니라 전체 inventory 중심으로 볼 수 있다.
- 리소스 상태와 metric, 최근 이벤트를 한 행에서 비교한다.
- Dashboard, RCA, Report의 공통 데이터 기반으로 재사용된다.

## 8.6 알림 & 이벤트

### 목적

OpenShift 이벤트와 Gateway 요약 이벤트를 이벤트 인박스로 정리한다. 반복 이벤트를 reason 기준으로 그룹화하고, 원본 이벤트와 연결 이슈를 함께 제공한다.

### 화면 구성

| 영역 | 기능 |
| --- | --- |
| Event Stream bar | 총 event 수, Critical, Warning, Normal, 최근 동기화, 보기 모드 |
| 이벤트 인박스 | 그룹 보기 또는 원본 보기 |
| 검색 | reason, pod, namespace 검색 |
| severity 필터 | 전체, 정상, 주의, 위험 |
| 보기 모드 | 그룹 보기, 원본 보기 |
| Normal 표시 | 정상 lifecycle 이벤트 접기/표시 |
| reason/object 필터 | 이벤트 reason과 object kind 기준 select |
| pagination | 페이지당 10/25/50 |
| 연결된 이슈 | 이벤트와 관련 있는 issue queue 항목 |
| 상세 drawer | Namespace, Count, Last seen, Related issue, Message, Raw events, Commands |

### 대표 사용 흐름

1. 알림 & 이벤트 메뉴를 연다.
2. Critical/Warning 수를 확인한다.
3. `그룹 보기`에서 반복 이벤트를 reason 기준으로 확인한다.
4. 특정 이벤트 그룹을 열어 raw events와 command를 확인한다.
5. 연결 이슈가 있으면 상세 drawer에서 이슈를 연다.
6. 필요 시 RCA 센터로 이동해 증거 패키지를 구성한다.

### 교육 포인트

- Kubernetes event는 양이 많으므로 반복 이벤트 그룹화와 Normal 접기가 중요하다.
- 이벤트는 원인 그 자체가 아니라 RCA의 증거 중 하나로 설명해야 한다.
- 상세 drawer의 command는 운영자 검증 흐름을 표준화하는 역할을 한다.

### 강점 어필

- 이벤트 폭주 상황에서도 reason/object/severity/search로 빠르게 줄일 수 있다.
- 연결 이슈와 command를 함께 보여줘 "알림 확인 후 다음 행동"이 명확하다.
- Normal lifecycle 이벤트를 접어 중요한 장애 신호에 집중할 수 있다.

## 8.7 위키 문서 관리

### 목적

운영 런북, 정책 문서, 장애 대응 문서를 지식베이스로 관리하고 RCA와 AI 추천 액션에서 참조할 수 있도록 준비하는 화면이다.

### 현재 구현 상태

현재 화면은 샘플 문서 라이브러리와 업로드/색인 UI 중심이다. 실제 backend 저장/색인 연동은 향후 확장 대상이며, 교육 시 "운영 지식베이스 UX와 RAG 준비 구조"로 설명한다.

### 화면 구성

| 영역 | 기능 |
| --- | --- |
| 지식베이스 hero | collection, 색인 문서 수, 대기 수, 마지막 색인 |
| 액션 버튼 | 문서 추가, 인덱싱 세부 상태, 색인 재실행 |
| health strip | 운영 문서, 검증 완료, 검증 필요, 검색 chunk |
| 문서 라이브러리 | 검색, category filter, 문서 목록 |
| 문서 상세 drawer | 상태, category, summary, target scopes, linked issues, keywords, steps |
| 검색 테스트 | query별 검색 결과와 score, chunk, matching reason |
| 업로드 drawer | 파일 선택/drag-drop, collection, chunk size, 검색 범위 |
| 인덱싱 상태 drawer | pipeline 단계와 chunk 현황 |

### 샘플 문서

- CrashLoopBackOff 파드 대응 런북
- AIOps 조치 승인 정책
- OCP 업데이트 차단 사전 점검

### 지원 파일 형식 UI

- PDF
- DOC/DOCX
- Markdown
- TXT
- YAML/YML
- JSON
- LOG

### 대표 사용 흐름

1. 위키 문서 관리 메뉴를 연다.
2. 문서 라이브러리에서 장애 대응 문서를 검색한다.
3. 문서를 선택해 적용 대상, 연결 이슈, 키워드, 절차를 확인한다.
4. 검색 테스트에서 운영 질문이 적절한 문서와 매칭되는지 확인한다.
5. 문서 추가 drawer에서 신규 runbook 파일을 선택한다.
6. 고급 설정에서 collection과 chunk size를 조정한다.
7. 인덱싱 세부 상태에서 pipeline 흐름을 교육한다.

### 교육 포인트

- AI 운영의 품질은 모델만이 아니라 내부 런북 품질에 좌우된다.
- 검증됨/검증 필요/초안 상태로 운영 문서 품질 관리를 설명할 수 있다.
- chunk와 collection 개념을 RAG 교육에 활용할 수 있다.

### 강점 어필

- 조직의 운영 지식을 AI 답변과 RCA workflow에 연결하는 기반을 제공한다.
- 런북 문서의 검증 상태와 적용 대상을 명시해 잘못된 지식 사용 위험을 줄인다.
- 검색 테스트 UI로 문서가 실제 질문에 잘 매칭되는지 운영자가 확인할 수 있다.

## 8.8 보고서

### 목적

클러스터 상태, 주요 이슈, 실행 기록, RCA 증거를 운영 보고서로 생성한다. HTML 미리보기와 PDF 출력 흐름을 제공해 일일 운영 브리핑, 감사 제출, 용량 계획 자료로 활용할 수 있다.

### 보고서 유형

| 보고서 | 목적 | 주요 섹션 |
| --- | --- | --- |
| 일일 운영 브리핑 | 당일 클러스터 상태와 주요 이슈 요약 | 건강도 추이, 주요 이슈, 실행 권장, 미해결 알림 |
| RCA 증거 패키지 | 선택 이슈 기준 감사 제출용 패키지 | 이슈 요약, 증거 패키지, 의존성 경로, 런북 게이트, 실행 기록 |
| 월간 리소스 및 용량 리포트 | 30일 리소스/용량 계획 | 리소스 분포, 이슈 빈도, 증설 후보, 용량 계획 |

### 화면 구성

| 영역 | 기능 |
| --- | --- |
| 보고서 유형 | report template 선택, 상태 badge, primary/secondary signal |
| 보고서 작성/미리보기 | cover, health score, executive summary, scorecard, 주요 이슈, 실행 권장, metadata |
| 생성 설정 | 데이터 범위, 대상 이슈, 출력 형식, 포함 섹션, 데이터 소스 |
| 생성 버튼 | 보고서 생성 후 이력에 추가 |
| 다운로드 | HTML 다운로드, PDF 다운로드 |
| 보고서 이력 | 생성 이력, 예약 보고서, 내보내기 설정 |
| 보고서 viewer drawer | 생성된 report preview, HTML/PDF 다운로드 |

### 생성 설정

| 설정 | 값 |
| --- | --- |
| 데이터 범위 | 오늘 00:00-현재, 최근 24시간, 현재 스냅샷 |
| 대상 이슈 | RCA 증거 패키지 선택 시 issue queue 항목 |
| 출력 형식 | HTML, PDF, DOCX 준비 중 |
| 포함 섹션 | template별 section checkbox |
| 데이터 소스 | Cluster summary, Issue queue, AIOps activity, Audit ledger 등 |

### 대표 사용 흐름

1. 보고서 메뉴를 연다.
2. `일일 운영 브리핑`을 선택한다.
3. 데이터 범위와 출력 형식을 선택한다.
4. 포함 섹션을 조정한다.
5. 미리보기에서 executive summary와 주요 이슈를 확인한다.
6. 보고서 생성 버튼을 누른다.
7. 생성 이력에서 열고 HTML 또는 PDF로 저장한다.

### 교육 포인트

- 보고서는 단순 PDF 출력이 아니라 운영 데이터와 RCA 근거를 재사용하는 산출물이다.
- RCA 증거 패키지는 감사 제출과 장애 리뷰용으로 강조하기 좋다.
- 생성 이력, 예약 보고서, export 설정은 향후 운영 자동화 방향을 보여준다.

### 강점 어필

- 운영 현황을 수작업으로 정리하는 시간을 줄인다.
- 같은 데이터 원천에서 대시보드, RCA, 보고서가 일관되게 생성된다.
- 경영 보고, 장애 리뷰, 감사 대응을 하나의 제품 경험으로 연결한다.

## 8.9 설정

### 목적

Gateway 연결 상태, 정책 모드, 알림 채널, 데이터 보존 상태를 확인한다. 현재는 backend 저장 없이 포털 내 확인/시뮬레이션 UI로 제공된다.

### 화면 구성

| 영역 | 기능 |
| --- | --- |
| 로컬 화면 설정 banner | BE 저장 없는 UI임을 안내 |
| 게이트웨이 연결 | API URL, 클러스터, 상태 |
| 승인/실행 정책 | 정책 모드 select, 변경 실행, 조치 실행기, 감사 원장 |
| 알림 채널 | 운영 채널 알림, 감사 채널 알림, 포털 배너 알림 |
| 데이터 보존 | 감사 ConfigMap, 이벤트 polling, 샘플 데이터 표시 범위 |

### 대표 사용 흐름

1. 설정 메뉴를 연다.
2. Gateway API URL과 클러스터 표시가 올바른지 확인한다.
3. 정책 모드가 현재 capability와 맞는지 확인한다.
4. 알림 채널 toggle을 통해 향후 운영 설정 UX를 설명한다.
5. 감사 ConfigMap과 이벤트 polling 기준을 확인한다.

### 교육 포인트

- 현재 설정 화면은 저장형 관리 콘솔이라기보다 운영 정책을 이해하는 데모 UI이다.
- capability 값은 Gateway 상태에서 읽고, select/toggle은 로컬 시뮬레이션 중심이다.
- 운영 도입 시에는 이 메뉴가 조직별 정책 설정 화면으로 확장될 수 있다.

### 강점 어필

- 기술 설정을 운영자가 이해할 수 있는 용어로 보여준다.
- 변경 실행, 실행기, 감사 원장 등 중요한 capability를 숨기지 않는다.
- 향후 알림/보존 정책 확장 여지를 명확히 제시한다.

## 9. 권장 교육 진행안

## 9.1 60분 기본 교육

| 시간 | 주제 | 메뉴 |
| --- | --- | --- |
| 0-5분 | 제품 개요와 강점 | 전체 |
| 5-15분 | OpenShift Console 플러그인 구조 | Dashboard, 정책 |
| 15-25분 | AI Assistant 기본 사용 | Assistant 오버레이 |
| 25-35분 | 장애 신호 탐색 | 포털 대시보드, 알림 & 이벤트 |
| 35-45분 | RCA 분석 흐름 | RCA 센터, 서비스 맵 |
| 45-55분 | 승인/실행/감사 | 실행 기록, 감사 |
| 55-60분 | 보고서와 Q&A | 보고서 |

## 9.2 90분 실습 교육

| 시간 | 주제 | 실습 |
| --- | --- | --- |
| 0-10분 | 아키텍처와 안전 경계 | OLS/Gateway/Action Executor 설명 |
| 10-25분 | 콘솔 Assistant | 현재 화면 기준 질문, quick prompt, 진행 타임라인 |
| 25-40분 | 대시보드에서 이슈 찾기 | 위험/주의 이슈 필터링, resource search |
| 40-55분 | RCA 케이스 분석 | 증거 패키지와 command bundle 복사 |
| 55-65분 | 서비스 맵 영향 경로 | relationship mode와 영향만 toggle |
| 65-75분 | 실행 기록과 감사 원장 | sample replay/live record 비교, audit bundle export |
| 75-85분 | 보고서 생성 | 일일 운영 브리핑 또는 RCA 패키지 생성 |
| 85-90분 | 운영 적용 논의 | 읽기 전용/실행 가능/실험 모드 분리 |

## 10. 역할별 설명 포인트

| 역할 | 관심사 | 강조 메뉴 | 핵심 메시지 |
| --- | --- | --- | --- |
| OpenShift 운영자 | 현재 장애가 무엇인지 빠르게 파악 | Dashboard, 알림 & 이벤트, Assistant | 콘솔 안에서 실시간 상태와 AI 분석을 연결 |
| SRE/플랫폼 엔지니어 | 원인 분석과 증거 검증 | RCA 센터, 서비스 맵, 클러스터 리소스 | Primary/Derived signal 분리와 command 기반 검증 |
| 승인자 | 변경 실행 전 통제 | 실행 기록, 정책, Assistant rail | plan digest, approval, executor 분리 |
| 감사 담당자 | 누가 무엇을 했는지 | 감사, 실행 기록, 보고서 | AuditRecord와 ExecutionRecord 기반 추적 |
| 관리자 | 운영 현황 보고 | 대시보드, 보고서 | health score, issue summary, report output |
| 보안 담당자 | 권한과 실행 경계 | 정책, 설정, 아키텍처 | UserToken 경계, read-only MCP, typed action allow-list |

## 11. 데모 스크립트 예시

### 11.1 운영 상태 확인

말하기 예시:

"먼저 포털 대시보드에서 전체 건강도와 즉시 확인해야 할 이슈를 봅니다. 여기서 중요한 점은 단순히 숫자만 보여주는 것이 아니라, 이슈 큐, 알림, 리소스 테이블, 활동 타임라인이 모두 연결되어 있어 운영자가 다음 행동으로 바로 이동할 수 있다는 점입니다."

시연 순서:

1. 포털 대시보드 열기
2. Health score 설명
3. 위험/주의 이슈 큐 필터 클릭
4. 클러스터 리소스 검색
5. 활동 타임라인 확인

### 11.2 AI Assistant 분석

말하기 예시:

"AI Assistant는 현재 콘솔 사용자의 권한과 현재 화면 context를 함께 사용합니다. 따라서 특정 Deployment 화면에서 질문하면 namespace와 대상 리소스를 따로 길게 입력하지 않아도 됩니다. 또한 어떤 도구를 호출하고 있는지 진행 타임라인으로 보여주기 때문에, 운영자는 답변이 어떤 증거 수집 과정을 거쳤는지 확인할 수 있습니다."

시연 순서:

1. Console에서 특정 resource 화면 열기
2. Assistant 열기
3. `조치 절차` quick prompt 클릭
4. 진행 타임라인 확인
5. Insight Rail의 cluster health와 AIOps 실행 상태 설명

### 11.3 RCA 증거 패키지

말하기 예시:

"RCA 센터는 원인 후보를 말로만 제시하지 않고 증거 패키지, 의존성 경로, 런북 게이트, 확인 명령까지 함께 제공합니다. 이 구조는 장애 대응 후 회고나 감사 제출 자료로 바로 이어질 수 있습니다."

시연 순서:

1. RCA 센터 열기
2. 조사 큐에서 케이스 선택
3. 원인 분석 캔버스 설명
4. 증거 패키지의 source/field/value/status 설명
5. 런북 게이트의 command 복사
6. RCA 번들 내보내기

### 11.4 승인/실행 기록

말하기 예시:

"AIOps가 실제 변경을 수행할 수 있는 환경에서도 변경은 제안, 봉인 계획, 승인, 실행 기록으로 나뉩니다. 이것이 일반 챗봇형 자동화와 가장 큰 차이입니다. 운영 변경이 구조화되고 감사 가능한 기록으로 남습니다."

시연 순서:

1. 실행 기록 메뉴 열기
2. 데이터 소스 strip에서 live/synthetic 여부 설명
3. 실행 추적 단계 선택
4. 실행 제어 게이트 확인
5. 감사 원장 필터 전환
6. 감사 번들 export

### 11.5 보고서 생성

말하기 예시:

"운영자는 장애 처리 후 다시 문서를 수작업으로 정리하는 경우가 많습니다. 보고서 메뉴는 대시보드와 RCA의 데이터를 재사용해 일일 운영 브리핑이나 RCA 증거 패키지를 생성합니다. HTML/PDF로 바로 산출할 수 있어 운영 보고와 감사 대응 시간을 줄일 수 있습니다."

시연 순서:

1. 보고서 메뉴 열기
2. 일일 운영 브리핑 선택
3. 데이터 범위와 출력 형식 선택
4. 포함 섹션 조정
5. 보고서 생성
6. 이력에서 열기
7. HTML/PDF 다운로드 설명

## 12. 고객 제안용 핵심 메시지

### 12.1 운영 효율

- 장애 신호 탐색, RCA, 명령 확인, 보고서 생성을 하나의 흐름으로 제공한다.
- 운영자가 여러 콘솔, Prometheus, 이벤트 로그, 문서 저장소를 오가며 수작업으로 연결하던 과정을 줄인다.
- Quick prompt와 화면 context로 반복 질문 입력을 줄인다.

### 12.2 보안과 통제

- 사용자 토큰 범위에서 관측하고, 민감정보와 권한 경계를 Gateway가 통제한다.
- 기본 관측은 읽기 전용이며, 변경은 typed action과 승인 workflow로 분리한다.
- 실험용 무제한 모드는 명확히 표시되어 운영 모드와 혼동하지 않는다.

### 12.3 감사 대응

- Gateway 감사 레코드, 실행 record, evidence reference, report output이 연결된다.
- 승인과 실행의 단계가 남아 사후 설명과 책임 추적이 가능하다.
- RCA 증거 패키지와 감사 번들 export를 통해 외부 보고나 내부 회고에 활용할 수 있다.

### 12.4 OpenShift 최적화

- OpenShift Console 플러그인, ConsolePlugin proxy, UserToken, OLS MCP tool, OpenShift API를 활용한다.
- Kubernetes resource relationship, Operator 상태, ClusterVersion update, Pod/Node/Metric/Event를 운영자 친화적으로 요약한다.
- OLM/OperatorHub 배포 흐름과 OpenShift 내부 registry 기반 운영 모델로 확장 가능하다.

### 12.5 교육/PoC 적합성

- 실제 cluster 연동과 샘플 replay가 공존해 PoC 환경 제약이 있어도 시연 가능하다.
- 실행 모드와 정책 상태가 UI에 명확히 드러나 보안 검토와 운영자 교육을 병행할 수 있다.
- 보고서와 위키 메뉴를 통해 단순 챗봇이 아니라 운영 포털 제품의 확장성을 보여준다.

## 13. 주의 사항 및 현재 범위

| 항목 | 설명 |
| --- | --- |
| 위키 문서 관리 | 현재는 샘플 문서와 업로드/색인 UX 중심이며 실제 저장/색인 backend 연동은 확장 대상 |
| 설정 메뉴 | BE 저장 없이 로컬 UI 상태를 시뮬레이션하는 영역 포함 |
| 실험 무제한 모드 | 로컬 랩/폐기 가능한 실험 환경 전용으로 설명해야 함 |
| 직접 명령 실행 | 운영 기본 흐름은 arbitrary shell이 아니라 typed action과 승인 workflow |
| OLS 관측 | live cluster 상태는 OLS MCP 도구 결과 기반으로 확인해야 하며 확인되지 않은 상태를 단정하지 않음 |
| 샘플 재생 | 실행 기록/RCA 샘플은 실제 클러스터 변경 이력이 아님 |

## 14. 용어 정의

| 용어 | 정의 |
| --- | --- |
| Gateway/BFF | 브라우저와 backend/OLS 사이에서 토큰 경계, 검증, redaction, SSE 정규화, 감사 이벤트를 담당하는 FastAPI 서비스 |
| OLS | OpenShift Lightspeed. OpenShift MCP 도구를 통해 사용자 토큰 기반 read-only 관측 수행 |
| UserToken | OpenShift Console 사용자의 현재 인증 토큰 |
| MCP tool | OLS가 사용하는 OpenShift 관측 도구. alert, event, pod, node, metric 등 |
| ActionProposal | 자연어 또는 UI 요청에서 생성되는 실행 후보 |
| SealedActionPlan | 승인 가능한 형태로 봉인된 변경 계획 |
| ApprovalDecision | 승인자 또는 정책에 의해 기록된 승인 결정 |
| ExecutionRecord | Action Executor가 수행한 실제 실행 결과 |
| Ledger | 감사/실행 원장 |
| RCA | Root Cause Analysis. 장애 원인 분석 |
| Evidence Pack | 원인 분석의 근거가 되는 API 결과, 이벤트, metric, command, collector 결과 묶음 |
| Runbook Gate | 실행 전 운영자가 확인해야 하는 표준 절차와 조건 |
| Synthetic Replay | 실제 record가 없을 때 교육용으로 보여주는 샘플 실행 흐름 |

## 15. 교육 마무리 Q&A 예상 답변

### Q. AI가 실제로 클러스터를 마음대로 변경하나요?

아니다. 기본 관측은 읽기 전용이다. 실행 가능 환경에서도 변경은 typed action, plan, approval, executor, execution record 흐름으로 분리된다. 실험 무제한 모드는 로컬 랩 전용으로 구분해서 사용해야 한다.

### Q. 사용자가 권한이 없는 리소스도 AI가 볼 수 있나요?

원칙적으로 현재 콘솔 사용자의 UserToken 범위를 사용한다. Gateway는 토큰을 경계 안에 유지하고, OLS는 사용자 권한 기준으로 OpenShift 도구를 호출한다.

### Q. 보고서는 실제 PDF 파일을 생성하나요?

현재 UI는 HTML report를 만들고 브라우저 인쇄 기능을 통해 PDF 저장을 지원한다. 보고서 viewer에서 HTML 다운로드와 PDF 다운로드 흐름을 제공한다.

### Q. 위키 문서 업로드는 실제 RAG 색인까지 되나요?

현재 화면은 샘플/UX 중심이며 backend 저장과 색인 연동은 확장 대상이다. 교육에서는 운영 지식베이스와 RAG 연동 구조를 설명하는 화면으로 활용한다.

### Q. Gateway가 없으면 포털을 사용할 수 없나요?

포털은 Gateway 연결 실패 시에도 데모 데이터를 표시해 UI 검토와 교육이 가능하도록 설계되어 있다. 실제 운영 판단은 live Gateway/OLS 연동 상태에서 수행해야 한다.

### Q. 기존 모니터링 도구와 차이는 무엇인가요?

기존 모니터링은 alert와 metric 중심인 경우가 많다. AIOps for OCP는 alert, event, resource inventory, topology, RCA, runbook, 실행 승인, 감사, 보고서를 하나의 운영 workflow로 연결한다.

## 16. 교육자가 마지막에 강조할 문장

"AIOps for OCP의 핵심은 AI에게 운영을 맡기는 것이 아니라, OpenShift 운영자가 더 빠르고 안전하게 판단하도록 실시간 증거, 표준 런북, 승인 실행, 감사 기록을 한 화면 흐름으로 연결하는 것입니다."

