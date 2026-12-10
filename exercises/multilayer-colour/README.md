# 과제 2 — 다층막 시뮬레이션과 D65 색 예측

에이전트에게 필요한 패키지 설치부터 실제 시뮬레이션·검증·그래프·색도 좌표까지 맡깁니다. 분석 코드를 직접 작성·실행하는 과제이며 가상의 결과를 문장으로 설명하는 과제가 아닙니다.

[한 번에 전달할 요청문](../../prompts/simulation-one-shot.txt) · [그래프 규칙](../../docs/plotting.md)

## 구조와 방향 — 순서를 뒤집지 마세요

**유리에서 위쪽으로 쌓은 순서:**

`BK7 glass | [MgF2 120 nm / ZnS 60 nm] × 6 | air`

사용자가 선택한 입사 방향은 **공기에서 코팅 표면으로 수직 입사**입니다. 따라서 TMM에 넣는 입사 순서는:

`air | [ZnS 60 nm / MgF2 120 nm] × 6 | BK7 glass`

총 12개 유한 박막, 입사/출사 매질까지 14개 매질입니다. `inputs/stack.json`과 `inputs/layers_incident_order.csv`를 서로 대조하세요. BK7은 수업용으로 명시한 기판 모델이며 실제 학생 시료의 유리와 동일하다고 주장하지 않습니다.

- 광학 모델: 평탄·균질한 coherent 박막, scalar 등방 근사. MgF2는 ordinary n을 사용합니다.
- 공기 n=1, BK7은 반무한 출사 매질. 기판 뒷면 반사와 벌크 흡수는 제외합니다.
- **투과광은 코팅을 지나 BK7으로 들어가는 전력 기준**입니다. 유리 뒷면을 나와 눈으로 관찰한 완제품 색은 아닙니다.
- ZnS k는 제공된 Querry 자료의 양의 값을 그대로 사용합니다. 흡수가 있으므로 R+T=1을 강요하지 않습니다.
- 문헌 광학상수: `data/optical_constants/materials_360_830nm.csv`. 출처·유효범위·근사는 해당 폴더 README에 있습니다.

## 설치와 실행
저장소 루트의 `.venv`에 `requirements.txt`를 설치합니다. `tmm-fast==0.3.0`, `plotnine==0.15.9`, `colour-science==0.4.7`을 확인합니다. GPU 없이 CPU complex128 계산으로 충분합니다. Windows는 `.venv/Scripts/python.exe`를 사용합니다.

`tmm_fast.coh_tmm(pol, N, T, Theta, lambda_vacuum, device='cpu')`의 공개 API는 **파장·두께 m, 입사각 rad**입니다. 굴절률 배열은 `[stack, layer, wavelength]`, 두께는 `[stack, layer]`, 출력 R/T는 `[stack, angle, wavelength]`입니다. 입사/출사 매질의 두께는 `inf`입니다. 이름 T가 두께 인수와 전력 투과 출력 양쪽에 쓰이므로 변수명을 명확히 하세요. 패키지 [공식 문서](https://github.com/MLResearchAtOSRAM/tmm_fast)를 확인합니다.

색 적분을 위해 **360–830 nm, 1 nm 간격**에서 계산하고, 주 스펙트럼 그림에는 **380–780 nm 가시광선 구간**을 표시합니다. 전체 계산 CSV를 보존합니다. 정입사에서 s,p 결과가 일치하는지 검사하고 비편광 값은 둘의 평균을 씁니다.

## D65 → CIE 1931 xy
`colour-science`의 **CIE 1931 2 Degree Standard Observer**와 **D65**를 동일한 360–830 nm / 1 nm 격자로 맞춥니다. 입력 표준 데이터 이름·버전·보간을 기록합니다.

- 반사 스펙트럼: `S_R(λ)=D65(λ)R(λ)`
- 투과 스펙트럼: `S_T(λ)=D65(λ)T(λ)`
- 공통 정규화: `K=100/∫D65(λ)ybar(λ)dλ`
- 각 스펙트럼에 대해 `X,Y,Z=K∫S(λ)[xbar,ybar,zbar]dλ`
- `x=X/(X+Y+Z)`, `y=Y/(X+Y+Z)`. 합이 0이면 색도 미정으로 보고합니다.

**각 빛의 Y를 따로 100으로 맞추지 않습니다.** 공통 D65 입력 기준 Y를 유지해야 반사·투과광의 상대 밝기를 잃지 않습니다. `D65*R`을 만든 뒤 `sd_to_XYZ(..., illuminant=D65)`로 D65를 다시 곱하지 마세요. 직접 적분 또는 `sd_to_XYZ(R, cmfs, illuminant=D65, method='Integration')` 중 일관된 경로를 선택하고 정규화를 검증합니다.

plotnine으로 CIE 1931 xy 스펙트럼 궤적, 보라색 연결선, D65 백색점, 반사·투과 점을 표시합니다. xy 좌표와 함께 Y도 보고합니다. XYZ/100에서 D65 기준 sRGB를 계산하여 색상 견본을 만들고, 원래 RGB와 표시용 [0,1] 클리핑 값을 모두 기록합니다. 범위 밖 값은 gamut 한계로 밝힙니다. 모니터 색은 근사 미리보기이며 절대적인 시각 판정이 아닙니다.

## 검사와 산출물
기본 경로 `outputs/multilayer-colour/`; 기존 출력은 새 `run-실제시각/` 폴더로 보존합니다.

- `spectra.csv`: wavelength_nm, R_s,T_s,R_p,T_p,R,T,A=1-R-T.
- `colours.csv`: 반사/투과/입사 D65의 XYZ, xyY, 클리핑 전/후 sRGB 및 gamut 플래그.
- `figs/spectra.{png,svg}`, `figs/cie1931_xy.{png,svg}`, `figs/colour_swatches.{png,svg}`.
- `simulation.py`: 계산·검사·저장·plotnine 그림을 재생성하고 실제 실행하는 코드.
- `summary.md`: 구조·층 순서·광학상수·색좌표·상대 밝기·근사 조건을 설명.
- `verification.json`, `reproducibility.txt`: 패키지/단위/입력 해시/검사 결과와 실제 실행 명령.

검사: 12개 층과 두께, 입력/출력 모양, 유한값, 정입사 s/p 동등성, 0≤R,T≤1와 A≥0(수치 허용오차 명시). 무흡수 대조 계산에서만 R+T≈1을 요구합니다. 공기/BK7 단일 계면 대조가 Fresnel 식과 맞는지 확인합니다. 입력 D65의 Y≈100과 백색점이 대략 (0.3127,0.3290)인지 확인합니다. 이 검사는 다층 결과 전체의 독립 검증과는 구별합니다.

## 참고
- TMM-Fast: https://doi.org/10.1364/JOSAA.450928
- tmm-fast: https://github.com/MLResearchAtOSRAM/tmm_fast
- Colour Science: https://colour.readthedocs.io/
- CIE 1931 observer: https://cie.co.at/datatable/cie-1931-colour-matching-functions-2-degree-observer
- CIE D65: https://cie.co.at/datatable/cie-standard-illuminant-d65
