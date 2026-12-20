# AI 면접 연습 시스템 (초기 버전)

이력서로 면접 질문을 만들고, 답변 내용과 표정, 시선, 자세를 함께 채점하는 Python 프로그램입니다. 세종대학교 2026년 1학기 캡스톤디자인 3인 팀 프로젝트의 2026년 5월 초기 코드입니다.

**완성본은 [Signal Catch](https://github.com/eunsoo03181/2026_CapstoneDesign)입니다.** 팀원 저장소에 있으며, 웹 화면, 꼬리 질문과 압박 질문, 음성 전달 습관 분석 등이 추가되었습니다.

최종보고서: [PDF](docs/final-report.pdf) · [Word](docs/final-report.docx)

## 동작 순서

```mermaid
flowchart LR
    A["이력서"] --> B["질문 생성 (OpenAI)"]
    B --> C["음성 답변 녹음"]
    C --> D["텍스트 변환 (CLOVA Speech)"]
    D --> E["답변 평가 80점 (OpenAI)"]
    F["카메라 분석 (MediaPipe)"] --> G["비언어 20점"]
    E --> H["종합 100점"]
    G --> H
```

카메라 분석은 시작할 때 3초 동안 개인별 기준값을 잡고, 면접이 진행되는 동안 별도 스레드에서 실행됩니다.

## 파일

| 파일 | 내용 |
|---|---|
| `run_interview.py` | 전체 흐름 실행 |
| `question_generator.py` | 이력서 맞춤 질문과 공통 질문 생성 |
| `speech_to_text.py` | 답변 녹음과 텍스트 변환 |
| `answer_evaluator.py` | 답변 내용 평가 |
| `nonverbal_analyzer.py` | 미소, 시선, 눈 깜빡임, 자세 측정 |
| `final_score.py` | 종합 점수 계산 |

## 실행 방법

카메라와 마이크가 필요합니다. 환경변수로 `OPENAI_API_KEY`, `NCP_CLIENT_ID`, `NCP_CLIENT_SECRET`을 설정한 뒤 실행합니다.

```bash
pip install -r requirements.txt
python run_interview.py
```
