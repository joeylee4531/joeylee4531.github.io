---
title: "Vercel 사고에서 API 키는 어떻게 노출됐을까?"
date: "2026-11-30"
description: "Vercel의 2026년 4월 침해 사고를 살펴보고, 키 교체와 환경 변수 조회 권한을 정리했다."
compact_header: true
permalink: /vercel-security-incident/
---

API 키를 환경 변수에 넣어 두면 누가 그 값을 다시 볼 수 있을까? 최근 1년간의 보안 사고를 공부하는 미션에서 첫 사례로 2026년 4월 Vercel 사고를 골랐다. 직원이 쓰던 외부 앱에서 시작된 침해가 일부 고객의 환경 변수까지 어떻게 닿았는지 살펴봤다. [Vercel 공식 사고 공지](https://vercel.com/kb/bulletin/vercel-april-2026-security-incident)

## 외부 앱에서 고객의 환경 변수까지

사고는 Vercel 직원이 사용하던 외부 AI 도구 Context.ai에서 시작됐다. Vercel에 따르면 공격자는 해당 도구의 Google Workspace OAuth 앱이 침해된 뒤 직원의 업무용 Google Workspace 계정을 탈취했다. 이어 그 직원의 Vercel 계정을 거쳐 내부 환경에 접근했다. 그곳에서 일부 고객의 환경 변수 값을 평문으로 읽었다. [Vercel 공식 사고 공지](https://vercel.com/kb/bulletin/vercel-april-2026-security-incident)

OAuth는 외부 앱에 필요한 권한을 맡길 때 쓰는 방식이다. 이번 사고의 직접적인 출발점은 그 외부 앱의 침해였다. 탈취된 직원 계정으로 Vercel 내부 환경에 들어갈 수 있었다. 그 안에는 복호화해 읽을 수 있는 고객 변수가 있었다. 두 조건이 겹치면서 피해가 고객에게까지 번졌다. Context.ai가 처음 어떻게 침해됐는지, Vercel 내부에서 구체적으로 어떤 권한이 고객 변수 접근을 허용했는지는 공개 공지에서 확인하기 어렵다. [Vercel 공식 사고 공지](https://vercel.com/kb/bulletin/vercel-april-2026-security-incident)

당시 Vercel에서 `Non-sensitive`는 저장한 값을 나중에 다시 읽을 수 있는 환경 변수를 가리켰다. API 키나 데이터베이스 접속 정보도 이 방식으로 저장하면 다시 읽을 수 있었다. 공개 공지로 확인할 수 있는 피해는 일부 고객의 환경 변수 값이 노출됐다는 데까지다. 공격자가 그 키를 사용해 다른 서비스의 개인정보까지 가져갔는지는 확인하기 어렵다. [Vercel이 공개한 피해 범위](https://vercel.com/kb/bulletin/vercel-april-2026-security-incident#who-is-impacted)

## 키 교체를 안내하고 로그로 추가 피해를 확인했다

| 공지 날짜 | Vercel이 공개한 조치와 조사 결과 |
| --- | --- |
| 4월 19일 | 외부 앱에서 시작된 침해 경위를 설명했다. 처음 확인한 피해 고객에게는 노출된 키를 즉시 교체하라고 알렸다. |
| 4월 20일 | Vercel이 배포한 npm 패키지에는 침해가 없음을 확인했다. 다중 인증과 환경 변수 관리 지침도 보강했다. |
| 4월 22~23일 | 네트워크 요청과 환경 변수 조회 기록을 더 살펴 이번 사고의 피해 계정을 추가로 찾아 통지했다. 별개의 침해로 보이는 계정에도 개별 안내했다. |
| 10월 16일 | 사고 관련 시정 조치가 완료됐다고 발표했다. |

날짜는 Vercel 공지 표기를 따랐다. 처음 알린 피해 범위는 로그를 더 조사한 뒤 넓어졌다. 계정과 환경 변수, 조회 시각이 기록에 남아 있으면 조사 범위를 좁히고 피해 고객에게 어떤 키를 바꿔야 하는지 안내하는 데 도움이 된다. Vercel은 외부 보안 전문가와도 조사했다. 고객에게는 키 교체 외에 활동 기록과 최근 배포 내역을 살펴보라고 권고했다. [Vercel 공식 사고 공지와 대응 권고](https://vercel.com/kb/bulletin/vercel-april-2026-security-incident#recommendations)

## 환경 변수 값을 바꾸면 예전 키는 어떻게 될까?

처음에는 Vercel에서 환경 변수 값을 바꾸면 예전 키도 무용지물이 된다고 생각했다. 환경 변수를 바꾸면 내 앱이 새 키를 쓰게 된다. 기존 키는 발급처에서 폐기하거나 만료되기 전까지 유효할 수 있다.

결제 API 키를 바꿀 때는 결제 서비스에서 새 키를 발급해 배포에 적용하고 정상 작동을 확인한 뒤 기존 키를 폐기한다. 노출된 키가 이미 악용되고 있다면 발급처에서 먼저 차단하는 편이 안전하다. 키가 살아 있던 동안 어떤 요청이 들어왔는지는 결제 서비스의 기록에서 확인한다. [Vercel 고객 대응 권고](https://vercel.com/kb/bulletin/vercel-april-2026-security-incident#recommendations)

## 앱이 키를 쓰는 권한과 직원이 읽는 권한을 나눈다

배포된 앱에는 실행에 필요한 API 키를 전달하고 배포 상태를 확인하는 직원에게는 상태 조회 권한만 주는 방식이 있다. 일반 업무 계정에 고객의 비밀값을 다시 읽는 권한을 주지 않으면 그 계정이 탈취됐을 때 피해를 줄일 수 있다. 업무 계정에 연결할 외부 앱을 승인할 때도 어떤 정보에 접근해야 하는지 확인하고 쓰지 않는 연동은 해제하는 편이 좋다.

Vercel은 8월 24일 환경 변수 설정을 `Config`와 `Secret`으로 구분했다. `Config`는 권한이 있는 팀원이 저장 후에도 값을 확인할 수 있다. `Secret`은 배포에서 사용할 수 있고 새 값으로 교체할 수 있다. 저장한 값을 팀원이 다시 조회할 수는 없다. 운영 환경의 비밀값을 미리보기나 개발 환경에서 쓰는 값과 다르게 지정하도록 요구하는 팀 정책도 추가했다. [Vercel 환경 변수 변경 공지](https://vercel.com/changelog/environment-variables-now-use-config-and-secret-types)

내 프로젝트에서는 지금 저장된 API 키를 누가 다시 읽을 수 있는지부터 확인하고 싶다. 그다음에는 키를 발급한 서비스와 유출 시 폐기할 위치를 내 기록에 남겨 두려 한다.

## 참고 자료

<style>
#post main ul.vercel-incident-references { margin-top:0; margin-bottom:8px; }
#post main ul.vercel-incident-references > li { margin:0; padding:1px 0; line-height:1.4; }
#post main ul.vercel-incident-references > li > p { margin:0; line-height:inherit; }
</style>

- [Vercel 2026년 4월 보안 사고 공지](https://vercel.com/kb/bulletin/vercel-april-2026-security-incident)
- [Vercel 환경 변수 Config·Secret 변경 공지](https://vercel.com/changelog/environment-variables-now-use-config-and-secret-types)
{: .vercel-incident-references }
