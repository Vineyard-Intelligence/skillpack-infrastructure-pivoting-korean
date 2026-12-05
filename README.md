# skillpack-infrastructure-pivoting-ko

Vineyard의 **Infrastructure pivoting (Korean, under test)** Skill Pack 한국어판입니다. 레지스트리에 실험판으로 게시되어 있습니다. 인프라 지표(IP·도메인·인증서) 하나로 시작해 연결된 인프라 범위로 확장하고, 공유 속성이 실제 연결인지 판별하여 추가적인 연관 인프라를 찾아내는 텍스트 조사 플레이북입니다.

| 항목 | 값 |
| --- | --- |
| 식별자 | `run.vineyard.skillpacks.infra_pivot_ko` |
| 버전 | `0.2.0` |
| 적용 대상 | `infrastructure.ip_address`, `infrastructure.domain`, `infrastructure.certificate`, `infrastructure.autonomous_system` |
| 필요 | — |

## When to use
- 분석가가 지표 하나를 주고 "여기에 무엇이 더 연결되어 있나"를 물을 때.
- 호스팅, DNS, 인증서, ASN, 웹 지문, 오리진, 과거 기록으로 단서를 확장할 때.
- 두 지표가 같은 운영자인지, 아니면 같은 사업자만 공유하는지 판단할 때.

한 노드에 대한 특정 사실이나 사람·계정·핸들 질문에는 쓰지 않습니다. 그때는 해당 수집 플러그인이나 "Account & identity pivoting"을 씁니다.

## Requirements
- 수행하는 홉에 필요한 수집 플러그인: DNS, RDAP, CT, ASN, 웹 프로브, Wayback.
- 노드와 엣지를 스테이징할 그래프 쓰기 권한.
- 능동 확인을 할 경우 분석가의 권한. 능동 확인은 데스크톱 전용이고 요청 시에만 실행합니다.

`requires`는 비어 있습니다. 프로젝트에 있는 플러그인을 그대로 쓰기 때문입니다.

## Structure
`overview`는 최상위 Markdown 문서입니다. 지금 하는 홉의 섹션 하나를 읽습니다. 각 섹션 본문은 자체 `#` 제목과 `##` 소제목을 가진 독립 Markdown 문서입니다.

| 섹션 | 읽을 때 | 출력 |
| --- | --- | --- |
| `discipline` | 엣지를 스테이징하기 전, 클러스터를 닫기 전, 동일 운영자를 주장하기 전 | 증거 레이블이 붙은 엣지, 모집단 추정치, 중단 결정 |
| `background-values` | 공유값이 구체적으로 보일 때 | 배경 또는 후보, 그 이유 |
| `prioritize` | 지표가 많거나 쿼리 예산이 제한적일 때 | 순위가 붙은 시드 목록과 검색 계획 |
| `settle` | 후보에 빈틈이 있을 때 | 승격된 엣지, 죽은 브랜치, 갈 수 없는 홉 |
| `source-check` | 포트·레코드·인증서가 한 출처에 없는데, 없는 것인지 아직 인덱싱되지 않은 것인지 가려야 할 때 | 커버리지 갭이 붙은 판정, 남은 검사 |
| `dns-pivot` | 도메인/IP 레코드 | IP, 네임서버, 메일/별칭 노드, 후보 도메인 |
| `cert-pivot` | 인증서/호스트/CT 결과 | 공유 인증서 엣지, 형제, 기본값 분류 |
| `asn-pivot` | IP의 ASN이나 주변 | AS 노드, announced-by 엣지, 탐색 공간 |
| `web-footprint` | URL의 빌드나 계정 질문 | shares-a-build 엣지, 계정 노드, 개수 |
| `cdn-origin` | CDN/WAF 뒤의 호스트 | 증거 레이블이 붙은 오리진 노드 |
| `historical` | 오래된 스냅샷이 중요할 때 | 날짜가 붙은 엣지와 오래된 연락처 |

## How it decides that a shared attribute means something

배경 목록을 외우는 방식이 아닙니다. 공유 속성은 희귀한 만큼만 두 대상을 연결합니다.

`discipline`이 던지는 질문은 하나입니다: **이 둘이 무관하다면, 이것을 공유할 가능성이 얼마나 되는가?** 즉, 얼마나 많은 무관한 주체가 같은 속성을 갖고 있는가입니다. 에이전트는 판단의 근거를 밝히고, 숫자를 가져올 수 있으면 추측 대신 셉니다. 그 네임서버가 서비스하는 도메인 수, 그 AS가 광고하는 프리픽스 수, 그 인증서를 제시한 호스트 수를 씁니다.

출처도 같은 원칙을 따릅니다. 한 인덱스에 없는 값은 미관측으로 기록합니다. `source-check`는 두 번째 독립 출처와 직접 관측으로 부재를 확인하고, 불일치는 커버리지 갭으로 기록합니다.

범위를 좁히는 것은 곱셈이지 개수 세기가 아닙니다. 단, 서로 다른 행위에서 나왔을 수 있는 속성끼리만 곱합니다. 하나의 호스팅 패널이 네임서버, 메일 레코드, 인증서를 클릭 한 번으로 설정한다면, 그 셋은 한 번의 결정을 세 방식으로 본 것이지 세 개의 독립된 합의가 아닙니다. 엣지는 도구 결과가 두 끝점을 함께 지목할 때만 긋습니다.

## Layout

| 경로 | 용도 |
| --- | --- |
| `skillpacks/infra-pivot.ko.skill.json` | Skill Pack 문서(개요 + 섹션 + 스타터) |
| `scripts/validate.py` | 형식·길이·스타터 변수 검사 |
| `.github/workflows/validate.yml` | PR에서 위 검사를 실행 |

## Source and translation
- 원문: [Vineyard-Intelligence/skillpack-infrastructure-pivoting](https://github.com/Vineyard-Intelligence/skillpack-infrastructure-pivoting) v2.6.0
- 번역 기준일: 2026-11-06
- 2026-12-02: `source-check` 섹션 추가. 한국어로 먼저 작성한 뒤 영문판에 반영했습니다.
- 2026-12-03: 2.5.0의 `summary`/페이지 `description`, 2.5.1의 추적 ID 규칙, 2.6.0의 `source-check`를 반영했습니다. `scripts/validate.py`도 두 가지 문서 형태(요약+페이지 / 레거시 한 줄)를 검사하도록 맞췄습니다.
- 팩 제목은 번역하지 않고 `Infrastructure pivoting (Korean, under test)`로 둡니다. `under test`는 레지스트리에 실험판으로 게시된 상태를 표시합니다.
- 섹션 제목(`#`, `##`)은 영어로 통일하고, 본문만 한국어로 옮깁니다.
- 섹션 id, 엣지 레이블, 필드명, 도구 이름은 원문 그대로 둡니다. 앱과 기존 그래프가 그 문자열을 기준으로 동작하고, 영문판과 한국어판을 함께 써도 레이블이 갈라지지 않게 하기 위해서입니다.

## Testing and installation

레지스트리에 `run.vineyard.skillpacks.infra_pivot_ko`로 게시되어 있습니다. 앱의 Marketplace에서 **Infrastructure pivoting (Korean, under test)** 를 설치하거나, 다음으로 테스트합니다.

- 저장소: https://github.com/Vineyard-Intelligence/skillpack-infrastructure-pivoting-korean
- JSON을 프로젝트의 **Run ▸ Skill packs ▸ Import skill pack…**으로 가져오기. `run.vineyard` 식별자는 가져올 때 `local.project.skillpacks.*` 사본으로 바뀌므로, 테스트에서는 바뀐 식별자나 표시 이름으로 엽니다.
- `python3 scripts/validate.py`로 문서를 검사하기.
- 앱의 Skill Pack 편집기에서 **Import** 후 저장해, 로더가 자르거나 버리는 필드가 없는지 확인하기.

## License

MIT