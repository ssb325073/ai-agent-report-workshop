# 과제 1 — ZnS 박막 분석을 Word 보고서로

## 맡길 일
ZnS 박막의 광학상수와 두께로 계산한 반사·투과 스펙트럼이 적분구 관측과 일치하는지 검토하고 **한국어 Word 보고서**를 완성하세요. 원본 실험 주제인 열증착 → 분광 엘립소미터 모델 분석 → 적분구 스펙트럼과 교차검증의 흐름을 따릅니다. 실제 증착이나 측정을 실행하는 과제가 아닙니다.

**SYNTHETIC: 이 과제의 모든 관측 신호와 후보 광학 모델은 교육용 합성 자료입니다.** 학생 제출물에서 추출한 원시 데이터가 아니며 원본 보고서의 수치·결론을 재현하지 않습니다. 본 실습은 범위를 좁혀 **ZnS / fused-silica glass** 한 시료를 다룹니다. Si 시료의 결과를 수행한 것처럼 추가하지 마세요.

[한 번에 전달할 요청문](../../prompts/report-one-shot.txt) · [그래프 규칙](../../docs/plotting.md)

## 자료와 조건
- `inputs/sphere_synthetic.csv`: 380–780 nm, 2 nm 간격의 201개 파장 × 독립 잡음 표본 3개 = 603행.
- `inputs/optical_models_synthetic.csv`: 같은 201개 파장에서 후보 A/B의 n,k와 기판 n,k.
- `inputs/case.json`: 입사 조건·단위·보정법·모델 가정.
- 광학 조건: 공기 → 단일 ZnS 층 → 투명한 두꺼운 fused-silica 기판 → 공기, 수직 입사. 막은 coherent, 기판 뒷면의 다중 반사는 incoherent하게 합산합니다. 기판 벌크 흡수는 제외합니다.
- 후보 A/B는 **모의 엘립소미터 분석 결과**입니다. Ψ,Δ 원시 데이터는 제공되지 않았으므로 직접 엘립소미터 피팅을 했다고 쓰지 않습니다. 같은 재료라도 부적절한 모델의 n,k가 독립 스펙트럼을 재현하지 못할 수 있다는 점을 조사합니다.
- 실제 두께는 추정 대상입니다. A/B 각각에 대해 **80–600 nm**에서 두께를 탐색합니다. 여러 시작점 또는 거친 격자 탐색 후 국소 최적화를 사용하여 간섭의 국소 최소를 확인합니다.

## 신호 보정
각 행의 counts 값은 암신호를 포함합니다. 파장별 표준판 반사율도 입력으로 주어집니다.

`R = (sample_reflection_counts-dark_counts) / (reflection_reference_counts-dark_counts) * reference_reflectance`

`T = (sample_transmission_counts-dark_counts) / (transmission_blank_counts-dark_counts)`

`A = 1-R-T`

분모가 양수이고 충분한지, 수치형·결측·중복 `(wavelength_nm,repeat_id)`·반복 수를 검사합니다. 원자료를 수정하거나 R/T/A를 0–1로 강제 잘라 맞추지 마세요. 작은 음의 관측 A는 잡음/보정 문제로 논의하며 에너지 생성으로 해석하지 않습니다. 3회 반복은 시간 순서가 아닌 합성 독립 표본입니다.

## 독립 스펙트럼 비교
`tmm-fast`의 `coh_tmm`으로 앞면의 Rf,Tf(공기 입사), Rrev,Trev(기판 입사)를 계산합니다. nm를 m로 바꾸고 s/p의 수직 입사 동등성을 확인하세요. 투과율은 출력의 **전력 T**이며 `abs(t)**2`로 대신하지 않습니다.

투명 기판/공기 뒷면 반사율을 `Rb=|(ng-1)/(ng+1)|²`라고 할 때:

`Rtotal = Rf + Tf*Trev*Rb/(1-Rrev*Rb)`

`Ttotal = Tf*(1-Rb)/(1-Rrev*Rb)`

이 모델은 흡수·산란이 없는 두꺼운 유리의 비간섭성 다중 반사입니다. 기판을 coherent한 얇은 층으로 넣어 미세 프린지를 만들지 않습니다. 이 과제의 T는 유리 뒷면을 지나 공기로 나오는 전력이고, **과제 2의 반무한 기판으로 들어가는 T와 정의가 다릅니다.**

A/B 각각에 대해 모든 원시 반복 표본의 R,T 잔차를 합친 SSE를 최소화하여 두께를 추정합니다. 모델 선택에는 별도의 R/T RMSE, 파장별 잔차와 물리적 개연성을 함께 사용합니다. 광학상수를 임의로 고쳐 맞추지 않습니다. 비교 그림에는 같은 파장 격자를 사용합니다.

## 실제 장비 참고 사진
![분광 엘립소미터](../../assets/photos/ellipsometer.jpg)

Mojmir Churavy, CC BY-SA 4.0, [원본](https://commons.wikimedia.org/wiki/File:FZU_AV_CR_Spectroscopic_Ellipsometer_A.jpg), 변경 없음. **본 합성 데이터의 측정 현장은 아닙니다.**

![적분구](../../assets/photos/integrating-sphere.jpg)

Electro Optical Industries / The Lamb of God 업로드, CC BY-SA 3.0, [원본](https://commons.wikimedia.org/wiki/File:Commercial_Integrating_Sphere.jpg), 변경 없음. 라이선스 링크와 보고서 재사용 조건은 [사진 출처](../../assets/photos/ATTRIBUTION.md)에 있습니다.

## 필수 산출물
기본 경로 `outputs/thin-film-report/`. 이미 존재하면 그 안에 `run-실제시각/`을 만듭니다.

- `report.docx`: 목적·이론·입력과 합성 조건·보정과 모델·결과·논의·결론·출처·재현 방법. 장비 참고 사진 2개와 적절한 캡션/저작자/라이선스를 삽입합니다.
- `corrected_spectra.csv`: 파장·반복 번호·보정 R,T,A.
- `summary.csv`: 파장별 n, R/T/A 평균·SD(ddof=1)·SEM.
- `model_comparison.csv`: 모델명, 최적 두께(nm), R RMSE, T RMSE, 합동 RMSE, 탐색 범위와 성공 상태.
- `calculated_spectra.csv`: 파장별 A/B의 계산 R,T,A와 평균 관측값·잔차.
- `figs/optical_constants.{png,svg}`: 후보 A/B와 기판의 n,k, 패널·범례 구별.
- `figs/spectra_comparison.{png,svg}`: 합성 관측 R/T(평균과 SD), A/B 계산 곡선.
- `figs/residuals.{png,svg}`: 관측−계산 잔차, R/T 패널, 0 기준선.
- `analysis.py`: 입력부터 DOCX까지 실제 재생성하고 실행되는 코드.
- `reproducibility.txt`: Python/패키지 버전·입력 해시·명령·단위·경계조건·실행 및 검증 결과.

그래프는 plotnine **0.15.9**로 작성합니다. 사진은 원본 파일을 삽입해 출처를 유지합니다. 표 수치가 CSV와 일치하는지, DOCX에 절·표·사진·그래프가 들어갔는지 다시 열어 확인하세요.

## 해석에서 지킬 선
- n,k,두께의 역문제는 모델과 조건에 의존합니다. “다른 모델보다 잘 맞음”과 “모델이 유일하게 참”은 다릅니다.
- 가상 관측과 모델의 일치를 실제 증착막 품질의 증거로 쓰지 않습니다.
- 뒷면 반사·거칠기·산란·보정은 원인 후보이지 잔차만으로 확정한 사실이 아닙니다.
- 다른 기판 위에서 얻은 n,k를 무비판적으로 옮기거나 가시광 k를 근거 없이 0으로 바꾸지 않습니다.
- 원본 학생 보고서는 정답집이 아닙니다. 진폭계수/전력계수, 위상부호, 피팅 방식은 패키지 정의와 검증으로 확인합니다.
