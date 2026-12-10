# 광학상수 입력과 출처

`materials_360_830nm.csv`는 360–830 nm, 1 nm 간격의 문헌 기반 입력입니다. 파장 단위는 nm, n과 k는 무차원입니다. 행마다 `MgF2_n/k`, `ZnS_n/k`, `BK7_n/k`, `fused_silica_n/k`가 있습니다. 실제 증착막을 측정한 값이 아닙니다.

원본은 refractiveindex.info-database의 `sources.json`에 적힌 고정 Git 커밋에서 받았습니다. 원본 YAML을 함께 보관하며, 데이터베이스는 **CC0 1.0**입니다. `LICENSE-CC0.txt`를 참조하세요.

| 재료 | 출처 | 이 과제에서의 처리 |
|---|---|---|
| MgF2 | M. J. Dodge, *Applied Optics* 23, 1980–1985 (1984), DOI: 10.1364/AO.23.001980 | ordinary-ray Sellmeier(formula 1), k=0. 단축 결정의 전 편광 텐서를 풀지 않고 scalar n_o로 근사 |
| ZnS | M. R. Querry, *Optical constants of minerals and other materials from the millimeter to the ultraviolet*, CRDEC-CR-88009 (1987) | tabulated n,k를 파장에 대해 각각 선형 보간. 작은 k도 보존 |
| BK7 | SCHOTT N-BK7 optical glass catalog, 원본 YAML의 출처 링크 | Sellmeier(formula 2). 반무한 출사 매질로 다루기 위해 k=0으로 근사; 벌크 흡수·뒷면 제외 |
| fused silica | I. H. Malitson, *JOSA* 55 (1965), DOI: 10.1364/JOSA.55.001205 | Sellmeier(formula 1), k=0. 과제 1의 별도 합성 기판 |

식의 파장 입력은 **µm**입니다. formula 1: `n²=1+c0+Σ[B_i λ²/(λ²-C_i²)]`; formula 2: `n²=1+c0+Σ[B_i λ²/(λ²-C_i)]`. CSV 생성 시 단위 변환 후 계산했습니다. 보간 범위 밖의 외삽은 하지 않았습니다.

가정: 균질·평탄한 계면, scalar 등방 근사, 표면 거칠기·산란·계면 혼합·두께 불균일 제외. 문헌 시료와 실제 증착막의 광학상수 차이 때문에 이 시뮬레이션을 제작 시료의 검증값으로 해석하면 안 됩니다.

과제 1은 `exercises/thin-film-report/inputs/optical_models_synthetic.csv`의 모의 후보 모델을 사용합니다. 과제 2는 이 폴더의 문헌 기반 `materials_360_830nm.csv`를 사용합니다. **두 과제의 기판 종류와 입력 광학상수는 서로 다릅니다.**
