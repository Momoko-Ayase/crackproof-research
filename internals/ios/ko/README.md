---
description: "Mach-O 보호 구조, 가상화된 초기화, IL2CPP 메타데이터 및 런타임 종료 메커니즘."
icon: apple-whole
---

# CrackProof for iOS 내부 구조

CrackProof for iOS는 ARM64 Mach-O 이미지에 보호 코드를 삽입한다. 이 형식은 사용자 정의 실행 가능 섹션의 가상화된 초기화 코드, 암호화된 IL2CPP 메타데이터와 메서드 토큰 교란, 프로세스 종료를 유발할 수 있는 런타임 검사로 구성된다.

Mach-O 초기화 테이블에는 가상화된 항목과 일반 네이티브 초기화 함수 항목이 모두 유지된다. 런타임은 IL2CPP가 메타데이터를 읽기 전에 메모리에서 복원한다.

## 섹션

<table data-view="cards"><thead><tr><th width="48"></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><i class="fa-folder-tree"></i></td><td><strong>파일 형식</strong></td><td>Mach-O 이미지 레이아웃, 사용자 정의 실행 가능 섹션 및 가상화된 초기화 항목.</td><td><a href="file-format/file-format.md">파일 형식</a></td></tr><tr><td><i class="fa-play"></i></td><td><strong>런타임</strong></td><td>가상화된 초기화, 보호 작업 스레드 및 프로세스 종료 경로.</td><td><a href="runtime/runtime.md">런타임</a></td></tr><tr><td><i class="fa-database"></i></td><td><strong>메타데이터</strong></td><td>암호화된 외부 IL2CPP 메타데이터 및 메서드 토큰 교란.</td><td><a href="metadata/metadata.md">메타데이터</a></td></tr><tr><td><i class="fa-compass"></i></td><td><strong>분석</strong></td><td>구조 검증, 런타임 관찰 근거 및 미확인 보호 메커니즘.</td><td><a href="analysis/analysis.md">분석</a></td></tr></tbody></table>

## Android SO와의 관계

CrackProof의 Android 및 iOS 버전은 모두 로드 시 보호 코드를 실행하고 IL2CPP 메타데이터를 보호한다. Android는 ELF64 라이브러리에서 중첩된 로더 스트림을 사용하고, iOS는 Mach-O 이미지에 가상화된 초기화 항목을 삽입한다. Android의 메타데이터 메커니즘에 대해서는 [Android SO 메타데이터 개요](https://app.gitbook.com/s/lHw4BUMHINzsXego7Ota/metadata/metadata)를 참조한다.
