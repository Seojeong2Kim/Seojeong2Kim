# Seojeong Kim (Jennifer) · 김서정

**Aspiring data analyst** focused on **automotive · battery · rehabilitation robotics** domains.  
자동차·배터리·재활로봇 분야 데이터 분석을 목표로 포트폴리오를 구축하고 있습니다.

Founder of **[Rose Morning](https://rose-morning-8c171.web.app)** · Former **Overseas Sales @ Coros Battery** (Oct–Nov 2026)  
Rose Morning 창업/운영 · 전 Coros Battery 해외영업 (2026.10–11)

[LinkedIn](https://www.linkedin.com/in/seojeong-kim-0b991b2a4) · [GitHub](https://github.com/Seojeong2Kim) · [Rose Morning](https://rose-morning-8c171.web.app) · [YouTube · Daily Jennie](https://www.youtube.com/@Seojeoong-2)

---

## About · 소개

Hannam University graduate (Feb 2026) in **English Language & Literature**, with a **teaching-certificate track** and **Mechanical Engineering** multi-major.  
한남대 영어영문학 · 교직이수 · 기계공학 다전공 (2026.02 졸업, GPA 3.5/4.5).

Selected as **1 of 2 Hannam students** for the **UC San Diego Qualcomm Institute AI** program (Jan–Feb 2024).  
한남대에서 2명 선발된 UCSD Qualcomm Institute AI 프로그램 이수.

Building on battery-industry exposure and AI learning-product experience, I build **Python machine-learning & Tableau Public data-analysis projects**.  
배터리 산업 경험과 AI 학습 제품 경험을 바탕으로 Python 머신러닝 및 Tableau Public 데이터 분석 프로젝트를 진행하고 있습니다.

---

## Experience · 경력

### Founder · Rose Morning *(side)*
**Oct 2026 – Present** · [Website](https://rose-morning-8c171.web.app)  
AI-enabled English learning brand: website, curriculum, metaverse/3D learning spaces, SEO registration, ChannelTalk support.  
AI 기반 영어 학습 브랜드: 웹·커리큘럼·메타버스/3D 학습 공간·SEO·고객 상담 구축.

### Overseas Sales · Coros Battery (Suwon)
**Oct 2026 – Nov 2026**  
International sales at a battery manufacturer — purchase orders, freight, logistics, and English communication with global clients.  
배터리 제조사 해외영업: 오더·운임·물류 조율 및 글로벌 고객 영어 커뮤니케이션.

---

## Projects · 프로젝트

### Stroke Risk Prediction · 뇌졸중 위험 예측
**Dec 2026** · [Repository](https://github.com/Seojeong2Kim/stroke-risk-prediction)
- Machine-learning screening classification on the Kaggle Stroke Prediction Dataset (5,109 records; 249 stroke cases, 4.9% imbalanced data, with a BMI-missing indicator)
- Extended my 2024 KICS paper workflow (Logistic Regression, Random Forest, XGBoost + undersampling) with class weighting, SMOTE comparison, threshold tuning, SHAP interpretation, and missed-patient error analysis
- Best model: Logistic Regression (**Recall 0.787**, **ROC-AUC 0.847**), with age as the strongest predictor
- 캐글 뇌졸중 데이터(5,109명) 기반 불균형 분류 모델 비교·임계값 조정·SHAP 해석·놓친 환자(거짓 음성) 오류 분석 수행.

### Rehab Orthosis & Exoskeleton Industry & Research Trends · 재활 보조기·외골격 및 재활로봇 동향 분석
**Dec 2026** · [Repository](https://github.com/Seojeong2Kim/rehab-orthosis-exoskeleton-trends)
- Analyzed global market estimates (GM Insights, Future Market Insights), yearly OpenAlex publication trends, and 13 Korean orthosis/rehab-robot company locations (mapped down to district/neighborhood level)
- Published bilingual (KO/EN) Tableau Public dashboards covering both orthosis/exoskeleton industry trends and **Rehab Robot Research 2** (global research trends, technology maturity, Korea vs. global comparison, and remaining challenges)
- Tableau Public: [Orthosis & Exoskeleton Overview (KO)](https://public.tableau.com/views/_17973216295690/sheet5) · [(EN)](https://public.tableau.com/views/RehabOrthosisExoskeletonIndustryandResearchTrendsEN/sheet5) · [Rehab Robot Research 2 (KO)](https://public.tableau.com/views/2_17975531880110/2) · [(EN)](https://public.tableau.com/views/RehabRobotResearch2-GlobalTrendsMaturityandKoreavsGlobalComparison/Dashboard1)
- 손목·발목·무릎 보조기 및 재활 외골격 산업·OpenAlex 논문 동향, 국내 기업 13곳 분포, 재활로봇 연구 2(세계 동향·도달 수준·국내외 비교·과제)를 한국어·영어 타블로 퍼블릭 대시보드로 공개 게시.

### Rose Morning — AI-enabled digital learning product
- Public site: https://rose-morning-8c171.web.app
- 3D web school: https://rose-morning-8c171.web.app/school3d/
- ZEP virtual school: https://zep.us/play/nza4qb
- City Campus (XR view / XR 화면): https://seojeong2kim.github.io/rose-morning-city-campus-xr/ · [repo](https://github.com/Seojeong2Kim/rose-morning-city-campus-xr) — first-person campus you can enter as an XR view on a Quest headset, and also open in the browser without a headset. 그룹 영어·AI 학습·소규모 오피스가 있는 1인칭 캠퍼스. Quest 등에서 XR 화면으로 들어가고, 헤드셋 없이도 브라우저에서 열림.
- Google sign-in · Google Search Console / Naver Search Advisor · ChannelTalk
- Iterating Three.js 3D UX from user feedback *(in progress)*

### JEWEL — KakaoTalk AI counseling chatbot for Rose Morning
**Nov 2026 – Present** · [KakaoTalk chat](http://pf.kakao.com/_CPUxeX/chat)
- Channel @jewel7: answers class format, fees, and free-trial questions from an official knowledge base, and also listens to personal worries
- Google Gemini (`gemini-3.5-flash-lite`) · Kakao i OpenBuilder skill server · Cloudflare Workers (`https://jewel-bot.jewel7.workers.dev`, bot release v2.7)
- Conversation memory (last 6 turns, 30-minute idle TTL) in cloud storage; fixed replies for frequent questions to stay within Kakao’s ~4-second timeout
- Warm, empathetic INFJ persona; human counselor handoff via the in-chat button
- 카카오톡 채널 @jewel7 AI 상담 봇. 로컬(ngrok) 서버를 클라우드로 옮겨 노트북을 꺼도 응답하도록 구축·운영 중. 테스트 기준 보통 1.5–2초 내 응답.

### ETF Desktop Widget — live ETF price watcher
**Nov 2026 – Present**
- Windows desktop widget that shows live ETF prices (USD and KRW), the day’s percent change, and the USD/KRW rate, with a watchlist and pinned favorites
- Frameless on-desktop window (no taskbar button, rounded corners, remembers position and size, single instance) that auto-fits its height to pinned tickers
- Built in C# / .NET with Windows Forms and Microsoft WebView2; first launched as an Edge app-mode shortcut, then moved to a native desktop app
- Packaged a one-click Windows installer and published a public [share page](https://etf-widget-seojeong.web.app) so other people can put the widget on their own desktop — not just a tool built for myself. One run of the setup file creates a desktop shortcut and launches the widget
- 브라우저를 열지 않고 데스크톱에서 ETF 시세와 원달러 환율을 보는 윈도우 위젯. 혼자 쓰려고 만든 데 그치지 않고, 다른 사람도 바로 설치해 쓸 수 있게 설치 파일과 공유 페이지를 공개. C#·WebView2로 구현. [설치·공유](https://etf-widget-seojeong.web.app)

### UCSD Qualcomm Institute AI Capstone (Jan–Feb 2024)
Participated in AI prediction work on osteoarthritis / osteoporosis (healthcare), presented at KICS.  
골관절염·골다공증 AI 예측 연구에 참여, 학회 발표.

### Content · 콘텐츠 *(side)*
- **Daily Jennie** — English culture Shorts · [YouTube](https://www.youtube.com/@Seojeoong-2) · [Instagram @jennifer_sjkim](https://www.instagram.com/jennifer_sjkim/)
- **Artbook** — one-page book-summary Reels · [Instagram @artbook_1page](https://www.instagram.com/artbook_1page/)
- Autonomous-driving news daily briefing routine (personal)

---

## Publication · 논문

**건강설문조사 데이터를 활용한 인공지능 알고리즘 기반 여성의 골관절염 및 골다공증 진단 예측 모델 개발**  
KICS Summer Conference 2024 (한국통신학회 하계종합학술발표회), June 2024  
*Published under former legal name: Kim Jeong-eun (김정은)*

---

## Education · 학력

| | |
|---|---|
| **Hannam University** | English Language & Literature · Teaching-certificate track · Mechanical Engineering multi-major · Grad. Feb 2026 · GPA 3.5/4.5 |
| **UC San Diego · Qualcomm Institute** | AI Capstone · Jan–Feb 2024 |
| **Universiti Sains Malaysia** | Exchange |
| **Presbyterian College (USA)** | Language study · 2023 |

**On-campus work-study (Hannam)** · International Exchange Team · Global Business Department Office  
한남대 교내 근로: 국제교류팀 · 글로벌비즈니스학과 사무실

**Credentials** · OPIc IH (Sep 2026) · Secondary English Teacher Certificate Grade 2 (Feb 2026) · Computer Specialist Grade 2 (2020)

---

## Skills · 스킬

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=mysql&logoColor=white)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat&logo=tableau&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-FF6F00?style=flat&logo=scikitlearn&logoColor=white)
![AI](https://img.shields.io/badge/AI-412991?style=flat&logo=openai&logoColor=white)
![SEO](https://img.shields.io/badge/SEO-4285F4?style=flat&logo=google&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=flat&logo=csharp&logoColor=white)

**Languages** · Korean (native) · English · Chinese  
한국어 · 영어 · 중국어

---

## Contact · 연락

[linkedin.com/in/seojeong-kim-0b991b2a4](https://www.linkedin.com/in/seojeong-kim-0b991b2a4)

---

<sub>Portfolio also on Notion · facts kept to verified experience only.</sub>
