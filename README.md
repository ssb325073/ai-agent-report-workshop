# Thin-Film Spectrum & Colour Workshop

에이전트에게 **다층막 TMM 계산 → 스펙트럼 가공 → D65 색·색도 분석 → 결과 검증**을 맡기는 실습입니다. 이 저장소에는 계산용 입력과 과제 안내만 포함합니다. 실험보고서는 각자 자신의 실험 자료에 적용하는 별도 활동으로 진행합니다.

## 실습 바로가기
- [계산 과제와 필수 산출물](exercises/multilayer-colour/README.md)
- [한 번에 전달할 요청문](prompts/simulation-one-shot.txt)
- [plotnine 그래프 규칙](docs/plotting.md)
- [광학상수 출처와 가정](data/optical_constants/README.md)

## 계산할 구조
기판에서 쌓는 순서: **BK7 | [MgF₂ 120 nm / ZnS 60 nm] × 6 | air**.

공기 쪽에서 수직 입사하므로 TMM 입력 순서는 **air | [ZnS 60 nm / MgF₂ 120 nm] × 6 | BK7**입니다. 유한층 12개이며, 투과율은 반무한 BK7으로 들어가는 전력입니다. 기판 뒷면은 포함하지 않습니다.

문헌 광학상수와 명시한 가정에 따른 **SIMULATION**입니다. 실제 제작·측정 결과로 표현하지 마세요.

## 자료 받기
[ZIP 다운로드](https://github.com/ssb325073/ai-agent-report-workshop/archive/refs/heads/main.zip) 후 압축을 풀거나, Git으로 받으세요.

```sh
git clone https://github.com/ssb325073/ai-agent-report-workshop.git
cd ai-agent-report-workshop
```

## 환경 준비
Python **3.12 권장**. 아래 명령은 macOS/Linux 기준이며 Windows는 강사의 별도 안내를 따르세요.

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -c "import plotnine, tmm_fast, colour; assert plotnine.__version__ == '0.15.9'; print('imports OK')"
```

설치는 프로젝트 `.venv`에만 수행합니다. 시스템 Python·Hermes 런타임·sudo는 사용하지 마세요. tmm-fast는 PyTorch를 가져오므로 다운로드 용량과 설치 시간이 필요하지만 GPU는 필수가 아닙니다. CPU로 계산합니다. 모델 접속 정보는 수업에서 별도로 안내합니다.

## 작업 위임과 결과 확인
에이전트의 작업 폴더를 이 저장소 루트로 설정하고 [요청문 전체](prompts/simulation-one-shot.txt)를 전달하세요. 한 번의 요청으로 수행한다는 뜻이며 내부 도구 호출이나 권한 확인을 생략한다는 뜻이 아닙니다.

출력 위치는 `outputs/multilayer-colour/`입니다. 기존 결과가 있으면 시각을 붙인 새 실행 폴더로 보존합니다.

- R/T/A 스펙트럼 CSV: 360–830 nm, 1 nm 간격.
- XYZ·xyY·원래/표시용 sRGB·gamut 플래그 CSV.
- plotnine 0.15.9로 작성한 스펙트럼·CIE 1931 색도·색상 견본 PNG/SVG.
- 실제 실행한 코드, 계산 요약, 검증·재현 기록.

학생은 층 순서·단위·에너지 보존 대조·D65 정규화와 적어도 한 가지 결과 수치를 직접 확인하세요. 색상 견본은 모니터용 근사이며, gamut 클리핑이나 기판 뒷면의 영향을 실제 제작 결과와 혼동하지 마세요.

## 배포 범위
실험보고서 과제, 합성 적분구 데이터, 장비 사진, 이전 Malus 과제는 현재 배포본에서 제외했습니다. 학생 원본 제출물·강사 정답·계정정보·서버 주소도 포함하지 않습니다. 광학상수 원본은 CC0 조건이며 [출처](data/optical_constants/README.md)를 보존합니다. 설치나 다운로드 성공을 실제 계산 완료로 대신하지 마세요.
