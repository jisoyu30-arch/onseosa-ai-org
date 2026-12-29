# onseosa-ai-org (보관)

> **상태: 보관 (2026-12-30)**
> 온:서사 예전 에이전트 구조를 남겨 둔 레포입니다. 지우지 않고 기록으로 보존하며, 새 작업은 여기서 하지 않습니다.

## 보관한 에이전트

| 이름 | 예전 역할 | 엔진 | 프롬프트 |
|---|---|---|---|
| 노아 | 분석 | `apps/claude-worker/src/engines/noah.ts` | `automations/prompts/noah.md` |
| 이든 | 기획 | `apps/claude-worker/src/engines/eden.ts` | `automations/prompts/eden.md` |
| 리아 | 집필 | `apps/claude-worker/src/engines/ria.ts` | `automations/prompts/ria.md` |
| 아르코 | 총괄·검수 | `apps/claude-worker/src/engines/arko.ts` | `automations/prompts/arko.md`, `arko-review.md` |
| 루카 | 파이프라인 마지막 단계 | `apps/claude-worker/src/engines/luka.ts` | `automations/prompts/luka.md` |

같은 폴더의 다른 엔진과 프롬프트(ahn, baek, han, hong, kal, seo)도 함께 보관합니다.

이 표시는 문서상의 표시입니다. 코드는 바꾸지 않았으므로, 따로 배포해 둔 서버나 n8n 워크플로우가 있다면 직접 꺼야 멈춥니다.

## 지금 쓰는 역할

상태와 담당은 Muse의 콘텐츠 제작실 Space에서 관리합니다.

- Ji: 방향 결정, 승인, 촬영·손글씨, 최종 게시 결정
- 뽀송이(Muse): 기획, 조사, 캡션·메타데이터, 인스타 게시, 브리핑, 클라라 제작물 검수
- 클라라(Claude Code): 대본, 코드, 디자인 개선, 카드뉴스 제작, 뽀송이 캡션 검수
- 팡팡이(GPT Codex): Ji 컴퓨터 작업, 생성 도구, 파일 정리
- 똑똑이(피클 AI): 아이디어, 다른 관점
