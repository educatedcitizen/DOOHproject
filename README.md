# 교통 데이터 기반 DOOH 광고 입지 1차 후보 분석

서울 **올림픽대로·강변북로**의 교통속도 및 GIS 자료를 활용해 **광고판 입지의 1차 현장조사 대상 도로 구간**을 찾는 수업 프로젝트입니다.

## 핵심 결과

- 분석 링크: **124개** (올림픽대로 61, 강변북로 63)
- 2026-11-01 ~ 2026-11-25 속도 API 기록: **73,970건** (과거 수집 당시 기준)
- 완전 수집: **23일**, 부분 수집: **2일**
- 고혼잡 패턴 분석: 완전 수집된 **평일 16일** 사용
- 중복되지 않는 속도 관측 패턴: **76개**
- 퇴근시간 속도 감소율 상위 **10개 패턴**을 1차 조사 대상으로 표시

이 결과는 **혼잡도 기준의 조사 우선순위**이며, 최종 광고판 설치 적합도·매출 전망·광고 노출량은 아닙니다.

## 저장소 구성

```text
DOOH_GitHub_제출용/
├── notebooks/
│   └── DOOH_입지분석_최종.ipynb  # 학습용 자세한 주석이 있는 최종 Colab 노트북
├── docs/
│   └── DOOH_발표자료_8장.html    # 인터넷 없이 볼 수 있는 수업 발표용 HTML
├── outputs/                   # 실행 후 생성할 CSV·지도 (Git에서 제외)
├── requirements.txt
├── .gitignore
└── README.md
```

## 실행 방법 (Google Colab)

1. `notebooks/DOOH_입지분석_최종.ipynb`를 Google Colab에서 엽니다.
2. Google Drive에 `MyDrive/DOOH_Project/data` 폴더를 준비합니다.
3. 아래 **필수 입력파일**을 해당 위치에 둡니다.
4. 코드 셀을 위에서 아래로 실행합니다.
5. 결과는 `MyDrive/DOOH_Project/outputs/final`에 저장됩니다.

**필수 입력파일**

```text
MyDrive/DOOH_Project/data/
├── seoul_road_speed_20261101_05.csv
├── 서비스링크 보간점 정보(LINK_VERTEX)_2025.xlsx
├── 서울_자치구_경계_2017.geojson
├── api_speed/td_speed_YYYYMMDD.csv                  # 완전 수집 날짜
├── api_speed_partial/td_speed_YYYYMMDD_partial.csv  # 부분 수집 날짜
└── N3A_E0032111.zip                                # 선택: 하천 배경
```

- 날짜별 API 파일 25개를 대신하여 **`td_speed_20261101_25_combined.csv` 합본 하나**로도 실행할 수 있습니다.
- `09월 서울시 교통량 조사자료(2026).xlsx`는 참고·후속 검증용입니다.
- 이 저장소는 **기수집 CSV를 사용하는 분석 전용**으로, 실행 중 API 인증키를 요구하지 않습니다.
- 입력 데이터는 저장소에 포함하지 않았습니다. 원본 데이터 및 이용 조건을 별도로 확인하세요.

### 로컬 Jupyter 실행

`pip install -r requirements.txt` 후 프로젝트 폴더의 위치에 맞게 노트북 첫 코드 셀의 `PROJECT_DIR`을 변경하세요. 지도 한글 글꼴은 운영체제별로 설치·지정해야 합니다.

## 주요 분석 흐름

1. 교통속도 파일 통합과 누락·중복 검사
2. 완전 수집 날짜 및 평일만 선택
3. 새벽(02~05), 출근(07~09), 퇴근(17~19) 시간코드의 링크별 평균속도 계산
4. 새벽 대비 출퇴근 속도 감소율 계산
5. 384개 관측값이 모두 동일한 링크들의 패턴 그룹화
6. GIS 링크 선형과 혼잡도 결합, 상위 10개 패턴 지도화
7. 교통량 측정지점 자료와의 관계를 참고 자료로 별도 표시

## 중요한 제한 사항

- **2026년 9월 교통량**과 **2026년 11월 교통속도**의 관측 기간은 다릅니다.
- F-01·F-02의 **유입·유출**과 도로 GIS의 **상행·하행**은 공식적으로 검증된 대응이 아닙니다.
- 실제 광고 입지 선정을 위해서는 **진행 방향별 가시성·규제·부지·경쟁시설·경제성** 평가가 추가로 필요합니다.
- 2026년 11월 24~25일의 누락된 관측값은 임의로 채우지 않았습니다.

## AI 활용

분석 로직 검토, Python 코드 설명 및 오류 수정, 발표 시각화 구성에 생성형 AI를 활용했고, 결과는 원본 데이터·검증 코드·지도 출력과 대조했습니다. 시행착오가 담긴 초기 개발 코드는 별도로 보존합니다.

## GitHub 업로드 예시

```bash
git init
git add README.md requirements.txt .gitignore notebooks/ docs/
git commit -m "Add documented DOOH site analysis notebook and presentation"
git branch -M main
git remote add origin https://github.com/계정명/저장소명.git
git push -u origin main
```

**주의:** 실제 데이터 파일, API 키, 개인 계정이 노출된 노트북 실행 출력은 올리지 마세요.
