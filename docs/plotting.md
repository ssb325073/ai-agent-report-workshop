# 그래프 규칙 — plotnine 0.15.9

- `importlib.metadata.version("plotnine")` 또는 `plotnine.__version__`으로 **0.15.9**를 확인합니다. 다른 버전으로 조용히 대체하지 않습니다.
- 모든 과학 그래프는 plotnine의 `ggplot` + `aes` + geom으로 만듭니다. `matplotlib.pyplot` 직접 호출이나 `colour.plotting` 기본 그래프를 사용하지 않습니다. plotnine 내부의 matplotlib 의존성과 폰트·벡터 출력용 `matplotlib.rcParams` 설정은 허용됩니다.
- 비교 데이터는 tidy/long 형식으로 정리하고 `geom_line`, `geom_point`, `geom_errorbar`, `facet_wrap` 등을 사용합니다. 측정/모델, R/T, 모델 A/B가 범례에서 명확히 구분돼야 합니다.
- CIE 색도도 역시 색일치함수로 계산한 스펙트럼 궤적을 `geom_path`, 보라색 연결선을 `geom_segment`, 색좌표를 `geom_point`, 라벨을 `geom_text`로 그립니다. `coord_fixed()`로 x/y 축척을 동일하게 합니다. 무채색 배경의 궤적이면 충분하며 장식적인 무지개 이미지는 필수가 아닙니다.
- 각 그림은 **PNG와 SVG 둘 다** 저장합니다. PNG는 200 dpi 이상, SVG는 수치 데이터가 벡터여야 합니다. `matplotlib.rcParams['svg.fonttype']='none'`으로 텍스트를 유지하세요. SVG 안에 래스터 이미지를 넣어 그래프를 대신하지 않습니다.
- 그림 크기·폰트·축 단위·범례를 통일하고 모든 비교 곡선과 필요한 점이 보이도록 합니다. 수치를 그럴듯하게 만들려고 자르거나 평활화하지 않습니다.
- 합성 관측 자료와 계산값에는 각각 `SYNTHETIC`와 `SIMULATION`을 표시합니다. SD와 SEM을 혼동하지 않습니다.
- 저장 후 실제 파일을 확인하고, 이미지 도구가 있으면 잘림·겹침·범례를 검사합니다. 이미지 검사를 못 했으면 구조 검사와 구분해 밝힙니다.
