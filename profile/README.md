<div align="center">

# Teacher Hub · 티처허브

<p><strong>학부모 문의와 교사 대응을 잇는 AI 학교 소통 서비스</strong></p>

<p>
  <a href="https://www.teacherhub.co.kr">
    <img src="./assets/teacherhub-cover.jpg" width="960" alt="티처허브 발표 표지. 교사 메시지함과 학부모 문의 작성 화면" />
  </a>
</p>

<p>
  🏆 <strong>2026 AI 상상챌린지 우수상</strong><br />
  참가자 1,041명 · 본선 72명(20팀) · 최종 3위
</p>

<p>
  <img src="https://img.shields.io/badge/React-087EA4?style=flat-square&amp;logo=react&amp;logoColor=white" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&amp;logo=typescript&amp;logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Spring_Boot-397415?style=flat-square&amp;logo=springboot&amp;logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/FastAPI-007E73?style=flat-square&amp;logo=fastapi&amp;logoColor=white" alt="FastAPI" />
</p>

<p>
  <a href="https://www.teacherhub.co.kr"><strong>서비스 바로가기</strong></a> ·
  <a href="https://github.com/ai-sangsang-challenge-team4/Frontend/blob/dev/docs/readme/teacherhub-presentation.pdf">발표 자료 (PDF)</a>
</p>

<p>
  <a href="https://github.com/ai-sangsang-challenge-team4/Frontend">Frontend</a> ·
  <a href="https://github.com/ai-sangsang-challenge-team4/Backend">Backend</a> ·
  <a href="https://github.com/ai-sangsang-challenge-team4/AI">AI</a>
</p>

</div>

<br />

## 01. 티처허브 소개

학부모 문의를 읽고 답변을 준비하는 과정은 교사에게 부담이 될 수 있습니다. 현직 교사 4명과의 인터뷰와 10명 대상 설문·프로토타입 평가를 바탕으로, 위험도가 높은 문의는 핵심 요청을 담은 완충 요약부터 확인할 수 있게 설계했습니다.

| 역할 | 티처허브에서 할 수 있는 일 |
| --- | --- |
| **학부모** | 전송 전 주의 표현과 수정 제안을 확인하고, 개인정보가 가려진 내용을 미리 봅니다. |
| **교사** | 받은 문의의 요약과 위험 판단 근거를 확인하고, 관련 규정·AI 답변 초안·공식 템플릿을 참고해 답변을 작성합니다. |
| **관리자** | 공유된 문의의 처리 상태를 관리하고, 긴급 문의의 위험도 하향 요청을 검토합니다. |

<br />

## 02. System Architecture

```mermaid
flowchart TD
    USER["학부모 · 교사<br/>관리자"] --> WEB["Frontend<br/>React · Vercel"]
    WEB <-->|"/api"| API["Backend<br/>Spring Boot"]
    API <--> DB[("MySQL")]
    API <-->|"AI 분석 요청 · 응답"| AI["AI Server<br/>FastAPI"]
    AI --> MODELS["LLM · RAG<br/>문맥 분석<br/>관련 규정 검색"]

    classDef primary fill:#3b5bdb,stroke:#314fca,color:#ffffff
    classDef secondary fill:#ebeffb,stroke:#3b5bdb,color:#1c1a1a
    class WEB,API,AI primary
    class USER,DB,MODELS secondary
```

Vercel은 웹의 `/api` 요청을 Spring Boot로 전달합니다. 백엔드는 문의의 개인정보를 마스킹한 뒤 AI 서버로 보내고, 분석 결과를 반영해 위험도를 계산하고 안전 정책을 적용합니다.

<br />

## 03. 프로젝트 구성

| 저장소 | 담당 영역 |
| --- | --- |
| **Frontend** | React·TypeScript 기반 역할별 웹 화면과 문의·답변 흐름 |
| **Backend** | Spring Boot 기반 인증·권한, 문의·대화 관리, 위험도 판정 및 안전 정책 |
| **AI** | FastAPI 기반 문맥 분석, 완충 요약 및 답변 초안 생성 |

<br />

## 04. Team Teacher Hub

<div align="center">

| 이름 | 역할 |
| :---: | :---: |
| **이채연** | AI · Planning |
| **나연우** | AI · Data |
| **최서아** | AI · Backend |
| **조예인** | Frontend · Design |

</div>

---

<div align="center">

**2026 · TEACHER HUB**

*학부모의 마음이 잘 전해지고, 선생님의 하루가 조금 더 편안해지기를.*

</div>
