# 상추 생육조사 프로그램 (Lettuce Growth Measurement Program)

상추 사진을 올리면 모델이 지상부와 뿌리를 자동으로 나누고, 사진 속 자를 읽어 길이 · 엽면적을 잽니다.<br>
자동 결과는 사람이 화면에서 확인하고 직접 고칠 수 있습니다. <br>
뿌리 그림은 RhizoVision Explorer 로 분석해 결과까지 엑셀로 받습니다.

**최신 버전 v1.1.0** — [Release](https://github.com/haribari01/lettuce-growth-measurement-program/releases/tag/v1.1.0) 에서 `LettuceApp_v1.1.0.zip` 을 받으세요.

## 실행
1. zip 을 내 PC 폴더에 받아 **모두 압축 풀기**
2. `LettuceApp_v1.1.0` 폴더의 **Start.bat** 더블클릭 → 브라우저가 열림
3. 자세한 사용법은 폴더 안 `상추 생육조사 프로그램 사용설명서.pdf`

필요 사양: Windows 64비트 · 그래픽카드 필요 없음(CPU 로 계산) · 인터넷 필요 없음 / 자료 저장 위치: `C:\LettuceProjects`

## 흐름
![프로그램 흐름](docs/images/00_flow.png)
- **모델:** 1 길이와 3 뿌리 분할에 쓰고, 2 엽면적은 색으로 잎을 분리합니다.
- **계산:** 길이 · 엽면적은 OpenCV · NumPy(프로그램 내부), 총근장 · 투영면적은 RhizoVision Explorer(외부 프로그램).
- **뿌리 분할을 하는 이유:** <ins>RhizoVision Explorer는 사진에 찍힌 밝은 부분을 모두 뿌리로 계산</ins>합니다.<br>
그래서 뿌리를 일일이 잘라 따로 찍지 않고, 길이를 잰 포기 사진에서 프로그램이 뿌리 부분만 잘라 넘깁니다.<br>
사진 한 장으로 길이와 뿌리 지표를 함께 얻어 조사 시간이 줄어듭니다.

## 테스트용 사진
`samples` 폴더에 있습니다.
- `samples/test1.jpg`: 포기 사진 (1 길이 · 3 뿌리 분할용)
- `samples/test2.jpg`: 잎 사진 (2 엽면적용)
  
## 화면
### 메인
![메인 화면](docs/images/01_main.png)
프로젝트 · 조사일 · 처리구 라벨을 만들고 할 일(1 길이 · 2 엽면적 · 3 뿌리 분할)을 고릅니다. 결과 엑셀은 오른쪽 위 <br>
[통합 다운로드] · [잔류 분석 엑셀] 로 받습니다.

### 1 길이
![1 길이 화면](docs/images/02_length.png)
모델이 지상부(초록)와 뿌리(주황)를 나누고, 접합부 기준으로 지상부 · 뿌리 · 전체 길이와 접합부 폭을 잽니다. <br>
틀린 점은 마우스로 끌거나 다시 찍어 고치고, Enter 로 완료합니다.

![1 길이 모델 결과](docs/images/02b_length_model.png)
모델 결과(M) — 모델이 찾은 상추 · 지상부 · 뿌리 영역과 점수를 보여 줍니다.
### 2 엽면적
![2 엽면적 화면](docs/images/03_leaf.png)
잎을 펼쳐 찍은 사진 1장 = 1포기. 잎마다 엽면적 · 엽장 · 엽폭과 엽수를 잽니다.
윤곽이 틀리면 더하기 · 빼기로 고칩니다.
### 3 뿌리 분할
![3 뿌리 분할 화면](docs/images/04_root.png)
모델이 포기마다 접합부 아래 뿌리 영역을 자동으로 잡아 PNG 로 내보냅니다. RhizoVision Explorer 로 총근장 · 투영면적을 분석하고, <br>
영역을 고치면 고친 뿌리만 다시 내보냅니다.

![3 뿌리 분할 미리보기](docs/images/04b_root_preview.png)
미리보기(M) — 내보낼 PNG 모습. 뿌리만 잘라 낸 그림입니다.
### 뿌리 분할 결과
![뿌리 분할 결과 확인 창](docs/images/05_root_result.png)
내보낸 PNG · RVE 인식 · RVE 처리 그림을 나란히 보며 뿌리마다 총근장 · 투영면적을 확인합니다.
### 조작법
![조작법](docs/images/05b_controls.png)
마우스 · 키보드 조작을 화면 안에서 바로 볼 수 있습니다.
### 요약
![요약 화면(1 길이)](docs/images/05c_length_summary.png)
각 화면의 [요약] 으로 처리구별 결과를 표 · 그래프로 모아 봅니다. 그림은 1 길이 요약입니다.
### 통합 엑셀
![통합 엑셀 요약 시트](docs/images/06_excel_total.png)
길이 · 엽면적 · 뿌리 결과를 조사일 × 처리구별 평균 · SD · 대조구 대비 % 표와 그래프로 한 파일에 받습니다.
### 잔류 분석 엑셀
![잔류 분석 엑셀](docs/images/07_excel_residue.png)
노란 칸에 무게 · 잔류농도를 넣으면 절대량 · 이행률 · 분포 비율 · 이행계수가 자동으로 계산됩니다.

## 함께 들어 있는 프로그램
- RhizoVision Explorer 2.0.3 (GPL-3.0) — Seethepalli A, Dhakal K, Griffiths M, Guo H, Freschet GT, York LM (2021) RhizoVision Explorer: open-source software for root image analysis and measurement standardization. *AoB PLANTS* 13(6): plab056. doi:10.1093/aobpla/plab056

## 라이선스
- 이 프로그램은 AGPL-3.0으로 공개합니다(저장소의 LICENSE 파일).
- 소스 코드: [Release](https://github.com/haribari01/lettuce-growth-measurement-program/releases/tag/v1.1.0)의 LettuceApp_v1.1.0.zip 안 `app` 폴더
- 모델: `app/models/r2.pt`. Ultralytics YOLO26(AGPL-3.0)으로 학습했습니다.
- 학습 노트북: [train_r2.ipynb](train_r2.ipynb) (Google Colab, T4 GPU)
- RhizoVision Explorer 2.0.3(GPL-3.0)은 수정 없이 함께 배포합니다.
- 구성 요소별 라이선스는 배포 파일의 `THIRD_PARTY_LICENSES.txt`에 있습니다.
