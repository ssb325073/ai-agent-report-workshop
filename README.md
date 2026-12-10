# Thin-Film AI Agent Workshop

두 과제를 통해 **실험자료 분석·보고서 작성**과 **수치 시뮬레이션**을 에이전트에게 맡깁니다. PPT나 기존 학생 제출물은 이 저장소에 배포하지 않습니다.

| 과제 | 맡길 작업 | 읽을 자료 | 한 번에 전달할 요청문 |
|---|---|---|---|
| 1. ZnS 박막 보고서 | 적분구 신호 보정 → 광학 모델 비교·두께 추정 → Word 보고서 | [과제 안내](exercises/thin-film-report/README.md) | [report-one-shot.txt](prompts/report-one-shot.txt) |
| 2. 다층막 시뮬레이션 | tmm-fast 설치·실행 → R/T → D65 반사·투과 색과 CIE 1931 xy | [과제 안내](exercises/multilayer-colour/README.md) | [simulation-one-shot.txt](prompts/simulation-one-shot.txt) |

**과제 1의 CSV는 새로 만든 교육용 합성 자료입니다.** 실제 학생의 실험 결과나 원본 보고서 그래프에서 복원한 데이터가 아닙니다. 과제 2는 문헌 광학상수와 명시한 가정에 따른 시뮬레이션입니다. 두 과제를 실제 측정으로 표현하지 마세요.

## 실제 장비 사진으로 이해하기

| 분광 엘립소미터 | 적분구 |
|---|---|
| ![분광 엘립소미터 참고 사진](assets/photos/ellipsometer.jpg) | ![상용 적분구 참고 사진](assets/photos/integrating-sphere.jpg) |
| 편광 변화 Ψ, Δ를 모델에 맞춰 n, k, 두께를 추정 | 기준 신호와 비교하여 반사·투과 신호를 정량화 |

왼쪽: Mojmir Churavy, [원본](https://commons.wikimedia.org/wiki/File:FZU_AV_CR_Spectroscopic_Ellipsometer_A.jpg), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). 오른쪽: Electro Optical Industries, Wikimedia Commons의 The Lamb of God 업로드, [원본](https://commons.wikimedia.org/wiki/File:Commercial_Integrating_Sphere.jpg), [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). 두 사진 모두 원본 파일을 변경하지 않았습니다. **장비의 실제 참고 사진이지 이 합성 데이터의 측정 현장 사진은 아닙니다.** [상세 출처·이용 조건](assets/photos/ATTRIBUTION.md).


## 시작하기
[ZIP으로 다운로드](https://github.com/ssb325073/ai-agent-report-workshop/archive/refs/heads/main.zip)한 뒤 압축을 풀고, `README.md`가 있는 폴더에서 터미널을 여세요. Git이 설치되어 있다면 다음 명령으로 받을 수도 있습니다.

```bash
git clone https://github.com/ssb325073/ai-agent-report-workshop.git
cd ai-agent-report-workshop
```

아래 환경 준비 명령은 macOS/Linux 기준입니다. Windows에서는 강사의 별도 안내를 따르세요. 모델 접속 정보는 수업에서 별도로 안내하며 이 저장소에 포함하지 않습니다.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -c "import plotnine, tmm_fast, colour, docx; assert plotnine.__version__ == '0.15.9'; print('imports OK')"
```

Python **3.12 권장, 3.11–3.14 지원 범위**입니다. Python 3.15를 기본으로 쓰는 경우 별도 지원 버전으로 가상환경을 만드세요. 설치는 이 실습의 가상환경에만 수행합니다. 에이전트가 실행할 Python도 이 폴더의 `.venv/bin/python`으로 지정합니다. `tmm-fast`는 PyTorch를 가져오므로 다운로드 용량과 설치 시간이 필요하지만 GPU는 필수가 아닙니다. CPU로 수행합니다. 시스템 Python·Hermes 런타임을 바꾸거나 sudo를 사용하지 마세요. 설치가 실패하면 오류를 강사에게 전달하고 완료했다고 가정하지 마세요.

그래프는 **plotnine 0.15.9**의 `ggplot`, `geom_line`, `geom_point`, `facet_wrap` 등으로 작성합니다. `matplotlib.pyplot`으로 직접 그리거나 `colour.plotting`의 기본 그림으로 대체하지 않습니다. plotnine 자체의 내부 matplotlib 의존성은 정상입니다. [그래프 규칙](docs/plotting.md)을 확인하세요.

## 한 번의 작업 위임
에이전트가 이 저장소 루트에 접근하도록 작업 폴더를 설정한 뒤 원하는 과제의 요청문 전체를 **한 번에** 전달합니다. 사용자 과제 요청 한 번이라는 뜻이며, 내부 도구 호출이나 권한 확인을 생략한다는 뜻이 아닙니다. 과제 1은 `outputs/thin-film-report/`, 과제 2는 `outputs/multilayer-colour/`를 사용합니다. 기존 출력이 있으면 실제 시각을 붙인 새 실행 폴더를 만들어 보존합니다.

- 입력 파일·가정·필수 산출물은 각 과제 안내에 구체적으로 정의되어 있습니다.
- 목표 출력: 계산된 CSV, plotnine PNG/SVG 그림, 실행 코드, 검증·재현 기록. 과제 1은 Word 보고서, 과제 2는 계산 요약과 색상 견본도 포함합니다.
- PDF는 선택 사항이며 별도 변환기 설치는 필수가 아닙니다.
- 강사용 생성 코드와 정답 검증 자료는 학생 입력에 포함하지 않습니다.

## 이전 Malus 연습 — 보존용

아래 파일은 이전 과제 기록이며 새 기본 과제의 입력이 아닙니다: `data/malus_synthetic.csv`, `docs/experiment.md`, `docs/report_requirements.md`. 현재 `prompts/report-one-shot.txt`는 **ZnS 박막 과제**를 가리킵니다.

### 이전 데이터 사전
CSV는 UTF-8, 쉼표 구분, 헤더 포함입니다. 결측치가 없는 19개 설정 각도 × 5회 = 95행의 합성 자료입니다. 각도는 0–180°를 10° 간격으로 설정합니다. 0°와 180°는 주기상 같은 방향이지만 서로 다른 모의 표본입니다.

| 열 | 의미 | 단위 / 형식 |
|---|---|---|
| `angle_deg` | 모의 분석기 설정 각도 | 도(deg), 정수 |
| `repeat_id` | 각 설정 각도에서의 독립 난수 표본 번호 | 1–5, 단위 없음; 시간 순서 아님 |
| `signal_au` | 가산 잡음이 포함된 모의 검출 신호 | arbitrary units (a.u.), 소수 |

`signal_au`는 와트나 실제 검출기 교정값이 아닙니다. 설정 각도는 오차가 없는 것으로 가정합니다. 반복 표본의 표준편차와 평균의 표준오차를 혼동하지 마세요. 자세한 가정은 `docs/experiment.md`를 참조하세요.

## 사용 및 출처
과제 설명은 본 실습을 위해 새로 작성했습니다. 학생 이름·학번·원본 제출물·강사 정답·서버 주소는 포함하지 않습니다. 외부 장비 사진에는 개별 CC BY-SA 조건이, 광학상수 원본에는 CC0 조건이 적용됩니다. [광학상수 출처](data/optical_constants/README.md)를 확인하세요. 데이터 생성·수치 패키지 검증은 특정 모델의 1-shot 보고서 성공 보장과 다릅니다. 이론·합성 가정·실제 코드 실행 결과를 구분하고, 확인하지 않은 장비 조건이나 문헌을 만들지 마세요.
