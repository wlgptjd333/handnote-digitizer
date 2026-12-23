# InkLog — 종이 점검일지 디지털화

현장은 지금처럼 종이에 씁니다. **사진 한 장이면 칸별 데이터로 쌓이고, 기준을 벗어난 값은 바로 경고합니다.**
문서는 외부로 보내지 않고 로컬에서 처리합니다.

> **개발 중입니다.** 지금은 점검표 양식과 칸 좌표 프로필까지 완성했고, 인식 엔진은 아직 없습니다.

## 왜 만드나

일반 OCR은 페이지를 글자 덩어리로 돌려줍니다. 어느 숫자가 온도인지, 체크박스가 체크됐는지, 값이 기준을 넘었는지는 알려 주지 않습니다. InkLog는 그 부분을 맡습니다.

```text
양식 정렬 → 칸별 인식 → 체크박스 · 서명 판정 → 범위 검증 → CSV
```

완성하면 같은 데이터로 기존 OCR 도구와 정확도 · 처리 시간을 비교할 계획입니다.

| 양식 | 내용 | 상태 |
|---|---|---|
| `worklog_v1` | 설비 일일 점검표 (칸 19개) | 양식 완성, 인식 엔진 개발 전 |

## 시작하기

```bash
git clone https://github.com/wlgptjd333/handnote-digitizer.git
cd handnote-digitizer
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## 양식 만들기

```bash
python scripts/make_form.py   # templates/ profiles/ labels/ 다시 생성
pytest                        # 양식 그림과 칸 좌표가 맞는지 확인
```

| 파일 | 내용 |
|---|---|
| `templates/worklog_v1.pdf` | 인쇄용 빈 양식 |
| `templates/worklog_v1.png` | 사진을 맞출 기준 이미지 (A4, 200dpi, 1654×2339) |
| `templates/worklog_v1_fields.png` | 칸 위치 확인용 (빨강 숫자 · 파랑 글자 · 초록 체크 · 보라 자유기재 · 주황 서명) |
| `profiles/worklog_v1.json` | 칸 좌표 `[x, y, w, h]`, 종류, 검증 규칙 |
| `labels/answers_template.csv` | 정답 입력 틀 |

양식을 바꿀 때는 JSON 대신 `scripts/make_form.py`를 고치고 다시 실행합니다. 그래야 그림과 좌표가 어긋나지 않습니다.

## 데이터 모으기

1. `templates/worklog_v1.pdf`를 A4에 **실제 크기(100%)** 로 인쇄합니다. "용지에 맞춤"은 끕니다.
2. 가상 값으로 채웁니다. 실제 개인정보는 쓰지 않습니다.
3. 네 귀퉁이 검은 사각형이 모두 나오게 찍어서 `data/raw/worklog_v1/S001.jpg` 형식으로 저장합니다.
4. `labels/answers_template.csv`를 `labels/answers_worklog_v1.csv`로 복사하고, 한 장에 한 줄씩 실제로 쓴 값을 적습니다.
   - `sample_id`: 파일 이름 (S001) / `writer_id`: 쓴 사람 번호 (W01 …)
   - 숫자칸: 적힌 그대로 / 체크칸: `양호` · `불량` · 빈칸 / 서명칸: `1`(있음) · `0`(없음)

원본 사진은 Git에 올리지 않고(`data/`는 gitignore), 정답 CSV만 커밋합니다.

## 폴더

```
scripts/make_form.py  양식 · 프로필 생성
src/profile.py        프로필 읽기, 칸 좌표 꺼내기
src/                  엔진 (전처리 → 정렬 → 칸별 인식 → 검증)
profiles/             양식 하나 = JSON 하나
templates/            빈 양식 이미지
labels/               정답 CSV
reports/              OCR 엔진 비교, 정확도 결과
web/                  결과 · 수정 화면
tests/
```

## 로드맵

- [x] 저장소, 점검표 양식
- [ ] 손글씨 30장 수집 + 정답 CSV, 기존 도구로 한 장 시험
- [ ] 전처리 + 귀퉁이 표식 정렬 + 칸 자르기 + OCR 엔진 비교
- [ ] 숫자 · 체크박스 · 서명 판정, 범위 검증, CSV 출력, 정확도 측정
- [ ] FastAPI 업로드 · 결과 · 수정 화면
- [ ] baseline 비교 리포트 (`reports/`)
- [ ] 선택: 합성 손글씨 증강, 라즈베리파이 스캔함, 두 번째 양식
