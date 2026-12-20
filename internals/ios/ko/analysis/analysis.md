---
description: "구조 검증, 런타임 관찰 근거 및 미확인 보호 메커니즘."
icon: compass
---

# 분석

Mach-O 섹션과 초기화 테이블로 가상화된 레이아웃을 식별한다. 메타데이터 구조 검사는 복원된 메서드 토큰 범위를 검증하고, 런타임 추적은 일반 프로세스 종료와 실행 상태 손상으로 인한 충돌을 구분한다.

## 분석 항목

<table data-view="cards"><thead><tr><th width="48"></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><i class="fa-list-check"></i></td><td><strong>검증 체크리스트</strong></td><td>Mach-O, IL2CPP 메타데이터 및 런타임 관찰을 위한 구조 검사 항목.</td><td><a href="validation.md">검증 체크리스트</a></td></tr></tbody></table>

현재 런타임 관찰은 초기화와 그 직후의 짧은 시간을 대상으로 한다.
