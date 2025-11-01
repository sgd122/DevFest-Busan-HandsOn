# 📣 DevFest Busan 2025 - 모두를 위한 Gemini 활용하기

## 🎯 프로젝트 소개

이 Hands-On 세션에서는 **Google Gemini AI**를 활용하여 나만의 **커리어 진로**를 분석하고, 구체적인 **실천 계획**을 도출하는 워크숍입니다.

### 주요 기능

- 🤖 **AI 기반 커리어 분석 챗봇**: Gemini AI를 활용한 대화형 커리어 컨설팅
- 📊 **맞춤형 진로 분석 보고서**: 개인화된 커리어 분석 및 Action Plan 생성
- 📎 **다중 파일 지원**: 이력서, 포트폴리오, 문서 등 다양한 형식의 파일 분석
- 📄 **보고서 생성**: HTML/JSON 형식의 상세한 분석 보고서 출력

---

## 📚 사전 준비사항

- **Google API 키** (Gemini API 사용을 위한)
  - 💡 [Google AI Studio](https://aistudio.google.com/app/api-keys)에서 API 키를 발급받을 수 있습니다
- **Google Colab 환경** 또는 Python 3.8+ 환경
- 본인의 현재 커리어 상황 및 관심사에 대한 생각

---

## 🔧 설치 방법

### 1. 환경 설정

이 프로젝트는 Google Colab에서 실행하도록 설계되었습니다. 로컬 환경에서 실행하려면 다음 패키지들을 설치해주세요:

```bash
pip install google-generativeai google-auth google-auth-oauthlib google-auth-httplib2
pip install pandas matplotlib seaborn
pip install Pillow
pip install PyPDF2 python-docx
```

### 2. API 키 설정

1. [Google AI Studio](https://aistudio.google.com/app/api-keys)에서 API 키를 발급받습니다
2. Colab 환경에서는 `userdata`에 키를 저장하거나, 실행 시 직접 입력할 수 있습니다

---

## 🚀 사용 방법

### Step 1: 환경 설정 및 라이브러리 설치

노트북의 첫 번째 셀을 실행하여 필요한 패키지들을 설치합니다.

### Step 2: Gemini API 인증 설정

```python
career_model = initialize_gemini_api()
```

API 키를 입력하여 Gemini API와 연결을 설정합니다.

### Step 3: 커리어 분석 챗봇 생성

```python
analyzer = CareerAnalyzer(career_model)
```

커리어 분석 챗봇 인스턴스를 생성합니다.

### Step 4: 대화 시작

```python
analyzer.start_analysis()
```

AI 컨설턴트와의 대화를 시작합니다.

### Step 5: 인터랙티브 대화

노트북의 대화형 셀을 실행하여 AI와 실시간으로 대화하며 커리어를 분석합니다.

**주요 기능:**

- 📝 메시지 직접 입력
- 📎 파일 첨부 (이력서, 포트폴리오, 문서 등)
- 💬 대화 맥락 유지

### Step 6: 리포트 생성

충분한 대화 후 최종 분석 보고서를 생성합니다:

```python
final_report = analyzer.generate_report()
analyzer.display_report(final_report)
```

**생성되는 리포트 항목:**

- 🎯 진로 방향성
- 💪 주요 강점
- 📈 개선이 필요한 영역
- 📋 실행 계획 (Action Items) - 우선순위별

**출력 형식:**

- HTML 리포트 (웹 브라우저에서 보기 좋게 표시)
- JSON 리포트 (백업 및 데이터 분석용)

---

## 📁 프로젝트 구조

```
DevFest-Busan-HandsOn/
├── DevFest_Busan_2025_Career_Analysis_HandsOn.ipynb  # 메인 노트북 파일
└── README.md                                          # 프로젝트 설명서
```

---

## 🎨 주요 클래스 및 함수

### `CareerAnalyzer` 클래스

커리어 분석을 위한 메인 클래스입니다.

**주요 메서드:**

- `start_analysis()`: 커리어 분석 대화 시작
- `ask_question(user_input, file_paths)`: 사용자 질문 및 파일 처리
- `generate_report()`: 대화 내용 기반 분석 보고서 생성
- `display_report(report)`: 리포트를 콘솔에 출력
- `create_html_report(report, output_filename)`: HTML 형식 리포트 생성
- `save_json_report(report, filename)`: JSON 형식 리포트 저장

---

## 💡 사용 팁

1. **구체적인 답변**: 더 구체적이고 상세한 답변을 하면 더 정확한 분석 결과를 얻을 수 있습니다
2. **파일 첨부 활용**: 이력서나 포트폴리오를 첨부하면 더 깊이 있는 분석이 가능합니다
3. **대화 맥락 유지**: Gemini는 대화 맥락을 유지하므로 이전 대화를 이어서 계속할 수 있습니다
4. **주기적인 리포트 생성**: 시간이 지나면서 커리어 상황이 변하면 리포트를 다시 생성하여 변화를 확인하세요

---

## 🔍 지원 파일 형식

- **텍스트 파일**: `.txt`, `.md`, `.py`, `.js`, `.html`, `.css`, `.json`, `.csv`
- **문서 파일**: `.pdf`, `.docx`
- **이미지 파일**: `.jpg`, `.png`, `.gif` 등 (이미지 분석 지원)

---

## 📝 리포트 출력 예시

생성된 리포트에는 다음 정보가 포함됩니다:

- **진로 방향성**: 현재 상황을 바탕으로 한 구체적인 진로 제안
- **주요 강점**: 개인의 강점 3가지
- **개선 영역**: 발전이 필요한 영역 3가지
- **Action Items**: 우선순위별 실행 계획 (각 항목별 제목, 설명, 예상 기간 포함)

---

## 🛠️ 문제 해결

### API 연결 오류

- API 키가 올바른지 확인하세요
- Google AI Studio에서 API 사용량 제한을 확인하세요

### 파일 읽기 오류

- 파일 경로가 올바른지 확인하세요
- 파일 형식이 지원되는지 확인하세요
- 파일 인코딩을 확인하세요 (UTF-8 권장)

---

## 📄 라이선스

이 프로젝트는 DevFest Busan 2025 Hands-On 세션용으로 제작되었습니다.

---

## 🙏 참고 자료

- [Google Gemini API 문서](https://ai.google.dev/docs)
- [Google AI Studio](https://aistudio.google.com/)

---

## 🎉 DevFest Busan 2025

**멋진 커리어 여정을 시작하세요!** 🚀

---

**Made with ❤️ for DevFest Busan 2025**
