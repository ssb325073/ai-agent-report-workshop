# Malus 법칙 AI 에이전트 보고서 실습

> **SYNTHETIC · 교육용 합성 데이터**. 이 자료는 난수로 생성한 모의 실험이며 실제 학생의 측정 결과가 아닙니다. 실제 장비·실험실·수행자·측정 날짜를 나타내지 않습니다. 연구 증거로 사용하지 마세요.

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
python -c "import numpy, pandas, scipy, matplotlib, docx; print('imports OK')"
```

Python 3.11 이상을 권장합니다. 설치는 이 실습의 가상환경에만 수행합니다. 에이전트가 실행할 Python도 이 폴더의 `.venv/bin/python`으로 지정합니다. 설치가 실패하면 오류를 강사에게 전달하고 완료했다고 가정하지 마세요.

## 한 번의 작업 위임
에이전트가 이 폴더에 접근할 수 있도록 작업 폴더를 설정한 뒤 `prompts/report-one-shot.txt`의 내용을 **한 번에** 전달합니다. 프롬프트를 한 번 준다는 뜻이지, 에이전트가 내부 도구를 한 번만 사용한다는 뜻은 아닙니다. 도구 실행 권한 확인은 별도로 필요할 수 있습니다. 결과물은 `outputs/`에 생성하게 합니다. 원본 입력은 수정하지 않습니다.

- 입력: `data/malus_synthetic.csv`, `docs/experiment.md`, `docs/report_requirements.md`
- 목표 출력: Word 보고서, 그림, 각도별 요약 CSV, 분석 코드와 재현 기록
- PDF는 선택 사항이며 별도 변환기 설치는 필수가 아닙니다.
- 강사용 생성 코드와 정답 검증 자료는 학생 입력에 포함하지 않습니다.

## 데이터 사전
CSV는 UTF-8, 쉼표 구분, 헤더 포함입니다. 결측치가 없는 19개 설정 각도 × 5회 = 95행의 합성 자료입니다. 각도는 0–180°를 10° 간격으로 설정합니다. 0°와 180°는 주기상 같은 방향이지만 서로 다른 모의 표본입니다.

| 열 | 의미 | 단위 / 형식 |
|---|---|---|
| `angle_deg` | 모의 분석기 설정 각도 | 도(deg), 정수 |
| `repeat_id` | 각 설정 각도에서의 독립 난수 표본 번호 | 1–5, 단위 없음; 시간 순서 아님 |
| `signal_au` | 가산 잡음이 포함된 모의 검출 신호 | arbitrary units (a.u.), 소수 |

`signal_au`는 와트나 실제 검출기 교정값이 아닙니다. 설정 각도는 오차가 없는 것으로 가정합니다. 반복 표본의 표준편차와 평균의 표준오차를 혼동하지 마세요. 자세한 가정은 `docs/experiment.md`를 참조하세요.

## 사용 및 출처
이 폴더의 설명은 본 실습을 위해 새로 작성한 교육 자료입니다. 제조사 설명서, 실제 학생 보고서, 장비 사진은 포함하지 않습니다. 이론·합성 가정·데이터에서 추정한 결과를 구분하고, 확인하지 않은 외부 문헌이나 DOI를 생성하지 마세요. 단일 프롬프트로 최종 보고서가 성공적으로 생성된다는 사전 검증이나 보장은 아닙니다.
