<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=130&section=header&text=KIM%20KWAN%20HO&fontSize=44&fontColor=fff&animation=twinkling" width="100%" alt="Header"/>

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=2800&pause=900&color=6366F1&center=true&vCenter=true&width=640&lines=%EC%88%AD%EC%8B%A4%EB%8C%80%ED%95%99%EA%B5%90+%C2%B7+%EC%95%8C%EA%B3%A0%EB%A6%AC%EC%A6%98+%C2%B7+Next.js;TypeScript+%EC%9B%B9+%EC%84%9C%EB%B9%84%EC%8A%A4+%EA%B0%9C%EB%B0%9C;RAG+%C2%B7+pgvector+%C2%B7+FastAPI;Dijkstra+%C2%B7+k-d+%ED%8A%B8%EB%A6%AC+%C2%B7+%EC%B5%9C%EB%8B%A8+%EA%B2%BD%EB%A1%9C;ROS+2+%C2%B7+Nav2+%C2%B7+AMR+%EC%9E%90%EC%9C%A8%EC%A3%BC%ED%96%89;C%2B%2B+OOP+%C2%B7+%ED%98%91%EC%97%85+%ED%95%84%ED%84%B0%EB%A7%81+%EC%B6%94%EC%B2%9C" alt="Typing intro"/>

<br/>

<a href="https://github.com/kim-kwanho">
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
</a>
<a href="https://leetcode.com/u/kim-kwanho/">
  <img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode"/>
</a>

<img src="https://komarev.com/ghpvc/?username=kim-kwanho&label=Profile%20views&color=6366f1&style=flat-square" alt="Profile views"/>

</div>

<img src="https://capsule-render.vercel.app/api?type=soft&color=6366f1&height=2&section=header" width="100%" alt="divider"/>

## 👋 About

> **OOP 도메인 모델링**을 축으로, 도메인 설계부터 배포·실행까지 이어지는 프로젝트를 만듭니다.
>
> - **AI / RAG** — FastAPI · pgvector 검색 게이트 · 근거 없으면 답하지 않는 파이프라인
> - **Web** — Next.js · TypeScript 실서비스 · Vite 데모 · Cloudflare Workers 배포
> - **Algorithms** — Dijkstra · k-d 트리 · C++ OOP 협업 필터링
> - **Robotics** — ROS 2 · Nav2 · YOLO AMR, 로컬 LLM 상위 주행 판단

<br/>

## 🛠 Tech Stack

<div align="center">
  <img src="https://skillicons.dev/icons?i=ts,react,nextjs,py,fastapi,postgres,supabase,cpp,docker,git&perline=5&theme=dark" alt="Tech Stack"/>
</div>

<p align="center">
  <img src="https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="pgvector"/>
  <img src="https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini"/>
  <img src="https://img.shields.io/badge/ROS%202-Humble-22314E?style=flat-square&logo=ros&logoColor=white" alt="ROS 2"/>
  <img src="https://img.shields.io/badge/Nav2-00A0DF?style=flat-square" alt="Nav2"/>
</p>

<br/>

## 🚀 Projects

<table>
  <tr>
    <td colspan="2" valign="top">

### AI / RAG

</td>
  </tr>
  <tr>
    <td colspan="2" valign="top">

### 🐦 [AskBuddy](https://github.com/2026-Unithon/AskBuddy) — 2026 유니톤 해커톤

<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
<img src="https://img.shields.io/badge/Next.js%2016-000000?style=flat-square&logo=nextdotjs&logoColor=white"/>
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/>
<img src="https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
<img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white"/>
<img src="https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white"/>
<img src="https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white"/>

카페 **업무 인수인계**를 대신하는 AI. 점주가 음성·영상·카톡·문서를 올리면 지식카드로 정리되고, 신입은 로드맵과 채팅으로 배운다.

**근거가 없으면 답하지 않는다** — 검색 게이트가 `miss`면 LLM을 아예 호출하지 않고 점주에게 넘긴다. 점주의 30초 답변이 그대로 매장의 영구 지식이 되는 순환이 제품의 핵심.

> 담당: **DB 스키마 24테이블 + pgvector** · 인증·초대코드 · **검색 게이트 `/reg/retrieve`** · 미답변 순환 백엔드
> 벡터 유사도만으로는 "주차 자리 어디예요?"와 "컵은 어디 있어요?"가 안 갈려서, 질문의 앵커 낱말이 카드 본문에 실제로 등장하는지 보는 그라운딩 검사를 얹어 오답을 걷어냈다.

🌐 [Live](https://askbuddy.kr) · 📂 [Repo](https://github.com/2026-Unithon/AskBuddy)

</td>
  </tr>
  <tr>
    <td colspan="2" valign="top">

### Web / Full-stack

</td>
  </tr>
  <tr>
    <td width="50%" valign="top">

### 🏭 [production_unit_web](https://github.com/kim-kwanho/production_unit_web)

<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/>
<img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white"/>
<img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white"/>

Python OOP 도메인을 TypeScript/Next.js로 포팅한 **스마트 팩토리** 웹

📂 [Repo](https://github.com/kim-kwanho/production_unit_web)

</td>
    <td width="50%" valign="top">

### ⛪ [hub_web](https://github.com/tech-hubworship/hub_web)

<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/>
<img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white"/>
<img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white"/>

허브(Hub) **예배·사역** 공식 웹 애플리케이션

🌐 [Live](https://hub-web-three.vercel.app) · 📂 [Repo](https://github.com/tech-hubworship/hub_web)

</td>
  </tr>
  <tr>
    <td width="50%" valign="top">

### 🚌 [hubup-quest](https://github.com/kim-kwanho/hubup-quest)

<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/>
<img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white"/>
<img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white"/>

허브업 **Q&A·버스 일정** 요청 프론트엔드

📂 [Repo](https://github.com/kim-kwanho/hubup-quest)

</td>
    <td width="50%" valign="top">

### 📸 [event-photobooth](https://github.com/kim-kwanho/event-photobooth)

<img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black"/>
<img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white"/>
<img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white"/>

행사별 **`event.json`**·Figma overlay만 바꿔 배포하는 **포토부스 키오스크** (카드/필름 · 4컷 · QR · Admin)

🌐 [Live](https://event-photobooth-kwanho.vercel.app) · 📂 [Repo](https://github.com/kim-kwanho/event-photobooth)

</td>
  </tr>
  <tr>
    <td colspan="2" valign="top">

### 💰 outreach-fee-manager

<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/>
<img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black"/>
<img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white"/>
<img src="https://img.shields.io/badge/%F0%9F%94%92%20Private-6B7280?style=flat-square"/>

교회 아웃리치 **회비·예산·지출** 대시보드

<sub>실제 회비 내역이 담겨 비공개로 운영합니다. 코드 열람이 필요하시면 말씀해 주세요.</sub>

</td>
  </tr>
  <tr>
    <td colspan="2" valign="top">

### Algorithms

</td>
  </tr>
  <tr>
    <td width="50%" valign="top">

### 🌌 [exoplanet-hop](https://github.com/kim-kwanho/exoplanet-hop)

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/>
<img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black"/>
<img src="https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white"/>
<img src="https://img.shields.io/badge/Cloudflare%20Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white"/>
<img src="https://img.shields.io/badge/Dijkstra-6366F1?style=flat-square"/>
<img src="https://img.shields.io/badge/k--d%20tree-6366F1?style=flat-square"/>

한 번에 갈 수 있는 거리가 막혀 있을 때, **지구에서 목적지 별까지 총 이동 시간이 가장 짧은 경로**를 찾는다.

NASA 호스트 좌표로 그래프를 만들고, **Dijkstra**가 누적 시간을 확정하면 **k-d 트리**가 반경 X 안의 후보를 고른다. 카탈로그 분석과 3D 웹 데모를 같이 둔다.

🌐 [Live Demo](https://exoplanet-hop-web.kim-kwanho.workers.dev) · 📂 [Repo](https://github.com/kim-kwanho/exoplanet-hop)

</td>
    <td width="50%" valign="top">

### 🎬 [movie-recommender](https://github.com/kim-kwanho/movie-recommender)

<img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white"/>
<img src="https://img.shields.io/badge/STL-00599C?style=flat-square&logo=cplusplus&logoColor=white"/>
<img src="https://img.shields.io/badge/Make-427819?style=flat-square&logo=gnu&logoColor=white"/>

유사 사용자 기반 **협업 필터링(KNN)** 영화 추천 CLI — OOP 상속 · CSV 영속성 · 통계/Export

📂 [Repo](https://github.com/kim-kwanho/movie-recommender)

</td>
  </tr>
  <tr>
    <td colspan="2" valign="top">

### Data Analysis

</td>
  </tr>
  <tr>
    <td colspan="2" valign="top">

### 🎵 [indie-top100](https://github.com/kim-kwanho/indie-top100) — 숭실대 AI데이터분석및실습 기말 튜토리얼

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white"/>
<img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white"/>
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white"/>
<img src="https://img.shields.io/badge/matplotlib-11557C?style=flat-square"/>
<img src="https://img.shields.io/badge/GitHub%20Pages-222222?style=flat-square&logo=githubpages&logoColor=white"/>

멜론 2026년 9월 인디 월간 Top100에서, **51–100위 곡의 음향 특징이 1–50위 평균에 가까운지** 본다. 듣기 메모에서 고른 아홉 특징을 표준화하고, 1–50위 거리의 중앙값을 경계로 하위권 후보를 센다.

주재찬과 함께 작성했다. 튜토리얼은 GitHub Pages에 올려 두었다.

🌐 [Live](https://kim-kwanho.github.io/indie-top100/) · 📂 [Repo](https://github.com/kim-kwanho/indie-top100)

</td>
  </tr>
  <tr>
    <td colspan="2" valign="top">

### Robotics / ROS 2

</td>
  </tr>
  <tr>
    <td width="50%" valign="top">

### 🤖 [AMR_firstTeam1](https://github.com/kim-kwanho/AMR_firstTeam1) — Toy Guide (fork)

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/ROS%202-Humble-22314E?style=flat-square&logo=ros&logoColor=white"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>

시각장애인 안내 **보조 AMR** — Nav2 · YOLOv8 · LLM · 대시보드 (팀 기여: sim 동기화·주행 안정화·문서)

📂 [Repo](https://github.com/kim-kwanho/AMR_firstTeam1) · 🔗 [Upstream](https://github.com/35194nadawon/AMR_firstTeam1)

</td>
    <td width="50%" valign="top">

### 🦾 [AMR_firstTeam2](https://github.com/kim-kwanho/AMR_firstTeam2) — Storagy

<img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white"/>
<img src="https://img.shields.io/badge/ROS%202-Humble-22314E?style=flat-square&logo=ros&logoColor=white"/>

**Storagy** 로봇 플랫폼 — SLAM · Navigation · 실로봇 bringup

📂 [Repo](https://github.com/kim-kwanho/AMR_firstTeam2)

</td>
  </tr>
  <tr>
    <td width="50%" valign="top">

### 🚗 driving-agent

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/EXAONE%204.0-8B5CF6?style=flat-square"/>
<img src="https://img.shields.io/badge/%F0%9F%94%92%20Private-6B7280?style=flat-square"/>

로컬 EXAONE과 카카오 길찾기로 **상위 주행 명령**을 고르는 연구·교육용 시뮬레이터. 실차는 제어하지 않습니다.

<sub>논문 작성 전에는 비공개로 둡니다. 코드 열람이 필요하시면 말씀해 주세요.</sub>

</td>
    <td width="50%" valign="top">
    </td>
  </tr>
</table>

<br/>

<img src="https://capsule-render.vercel.app/api?type=soft&color=6366f1&height=2&section=header" width="100%" alt="divider"/>

## 📊 GitHub Activity

<div align="center">

<img height="180" alt="GitHub Stats" src="https://readme-stats-fast.vercel.app/api?username=kim-kwanho&show_icons=true&theme=tokyonight&hide_border=true&icon_color=6366F1&title_color=6366F1&text_color=c9d1d9" />

</div>

<div align="center">

<sub>✨ Thanks for visiting!</sub>

</div>
