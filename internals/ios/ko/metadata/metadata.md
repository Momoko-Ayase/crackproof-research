---
description: "암호화된 외부 IL2CPP 메타데이터 및 메서드 토큰 교란."
icon: database
---

# 메타데이터

## 저장 레이아웃

분석한 iOS 레이아웃에서는 보호된 Mach-O 이미지가 암호화된 외부 `global-metadata.dat`와 함께 사용된다. 런타임은 IL2CPP가 메타데이터를 읽기 전에 메모리에서 복원한다.

## 메서드 토큰

CrackProof는 빌드별 매개변수를 사용해 메서드 토큰을 교란한다. 복원된 평문 메타데이터에서 각 IL2CPP image의 메서드 토큰은 연속된 유효 범위를 이루며, 이는 IL2CPP의 image 단위 메서드 인덱싱과 일치한다.

## Android와의 관계

Android SO는 버전에 따라 메서드 토큰 또는 `methodIndex` 순열을 사용하며 외부 또는 내장 형식으로 메타데이터를 저장한다. [Android SO 메타데이터 개요](https://app.gitbook.com/s/lHw4BUMHINzsXego7Ota/metadata/metadata)를 참조한다.

iOS 레이아웃은 Android의 외부 메타데이터 형식과 유사하다. 미해결 질문에는 토큰 순열이 동일한지, iOS에서 어떤 메타데이터 버전이 지원되는지, 내장 저장 형식이 존재하는지가 포함된다.
