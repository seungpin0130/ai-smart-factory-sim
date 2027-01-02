# 가상 반도체 팹 듀얼 AI 회의록

최근 120회. 전체 JSON 원장은 `logs/cycles/`에 보존됩니다.


## Cycle 114 · mock · 2027-01-02T08:17:16+00:00

상태 NORMAL / 챔버 32.2°C / EDS 98.2% / 청정도 17 / 펠리클 91.4% / 재고 176매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### ChatGPT 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 113 · mock · 2027-01-02T01:27:12+00:00

상태 NORMAL / 챔버 22.0°C / EDS 95.7% / 청정도 16 / 펠리클 95.1% / 재고 176매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### Gemini 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 112 · hold · 2027-01-01T20:16:01+00:00

상태 NORMAL / 챔버 22.0°C / EDS 98.2% / 청정도 3 / 펠리클 95.1% / 재고 208매


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 없음


## Cycle 111 · mock · 2027-01-01T12:15:02+00:00

상태 NORMAL / 챔버 27.5°C / EDS 96.4% / 청정도 5 / 펠리클 95.1% / 재고 262매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### Gemini 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 110 · mock · 2027-01-01T03:33:56+00:00

상태 WARNING / 챔버 40.0°C / EDS 90.74% / 청정도 9 / 펠리클 97.3% / 재고 286매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 50,
    "chiller_power": 85,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": false
}
```


### ChatGPT 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 50,
    "chiller_power": 85,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 50, 'chiller_power': 85, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 109 · hold · 2026-12-31T22:47:16+00:00

상태 NORMAL / 챔버 42.2°C / EDS 95.86% / 청정도 8 / 펠리클 100.0% / 재고 318매


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 없음


## Cycle 108 · mock · 2026-12-31T17:06:21+00:00

상태 WARNING / 챔버 56.2°C / EDS 95.86% / 청정도 15 / 펠리클 20.7% / 재고 118매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": true,
    "schedule_pm": true
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": true,
    "schedule_pm": true
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### ChatGPT 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": true,
    "schedule_pm": true
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': True, 'schedule_pm': True}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 펠리클 수명 한계: PM 예약


## Cycle 107 · mock · 2026-12-31T09:00:07+00:00

상태 WARNING / 챔버 52.7°C / EDS 96.13% / 청정도 16 / 펠리클 24.1% / 재고 172매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### Gemini 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 106 · mock · 2026-12-31T01:50:45+00:00

상태 WARNING / 챔버 45.8°C / EDS 96.42% / 청정도 15 / 펠리클 27.8% / 재고 217매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### ChatGPT 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 105 · mock · 2026-12-30T21:13:09+00:00

상태 WARNING / 챔버 58.5°C / EDS 92.66% / 청정도 30 / 펠리클 30.2% / 재고 247매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 50,
    "chiller_power": 85,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": false
}
```


### Gemini 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 50,
    "chiller_power": 85,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 50, 'chiller_power': 85, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 104 · mock · 2026-12-30T14:58:56+00:00

상태 WARNING / 챔버 58.2°C / EDS 96.8% / 청정도 13 / 펠리클 33.4% / 재고 292매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### ChatGPT 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 103 · hold · 2026-12-30T06:59:49+00:00

상태 NORMAL / 챔버 57.8°C / EDS 97.13% / 청정도 13 / 펠리클 36.6% / 재고 146매


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': True, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 다음 사이클 재고 부족 예방 발주


## Cycle 102 · mock · 2026-12-30T00:10:42+00:00

상태 NORMAL / 챔버 46.9°C / EDS 97.38% / 청정도 13 / 펠리클 39.8% / 재고 191매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### ChatGPT 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 101 · hold · 2026-12-29T18:34:21+00:00

상태 NORMAL / 챔버 44.7°C / EDS 97.64% / 청정도 13 / 펠리클 43.0% / 재고 236매


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 없음


## Cycle 100 · hold · 2026-12-29T10:30:56+00:00

상태 NORMAL / 챔버 42.1°C / EDS 97.9% / 청정도 13 / 펠리클 46.2% / 재고 281매


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 없음


## Cycle 99 · mock · 2026-12-29T02:48:33+00:00

상태 NORMAL / 챔버 39.1°C / EDS 98.15% / 청정도 13 / 펠리클 49.4% / 재고 126매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": true,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": true,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### Gemini 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": true,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': True, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 98 · hold · 2026-12-28T19:50:00+00:00

상태 NORMAL / 챔버 35.6°C / EDS 98.2% / 청정도 12 / 펠리클 52.6% / 재고 171매


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 없음


## Cycle 97 · hold · 2026-12-28T08:46:41+00:00

상태 NORMAL / 챔버 31.5°C / EDS 98.2% / 청정도 10 / 펠리클 55.8% / 재고 216매


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 없음


## Cycle 96 · mock · 2026-12-28T01:29:43+00:00

상태 NORMAL / 챔버 26.8°C / EDS 98.2% / 청정도 5 / 펠리클 59.0% / 재고 261매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### ChatGPT 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 95 · mock · 2026-12-27T21:16:34+00:00

상태 WARNING / 챔버 45.0°C / EDS 95.8% / 청정도 12 / 펠리클 59.0% / 재고 304매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 60,
    "chiller_power": 65,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": false
}
```


### Gemini 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 60,
    "chiller_power": 65,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 60, 'chiller_power': 65, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 94 · hold · 2026-12-27T16:49:43+00:00

상태 NORMAL / 챔버 43.4°C / EDS 98.2% / 청정도 11 / 펠리클 62.1% / 재고 158매


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': True, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 다음 사이클 재고 부족 예방 발주


## Cycle 93 · mock · 2026-12-27T09:53:01+00:00

상태 NORMAL / 챔버 29.0°C / EDS 98.2% / 청정도 6 / 펠리클 65.6% / 재고 212매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### Gemini 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 92 · hold · 2026-12-27T02:47:42+00:00

상태 NORMAL / 챔버 36.1°C / EDS 98.2% / 청정도 7 / 펠리클 68.3% / 재고 248매


실제 적용: `{'euv_throughput': 50, 'chiller_power': 85, 'auto_foup_order': False, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 없음


## Cycle 91 · hold · 2026-12-26T23:29:51+00:00

상태 NORMAL / 챔버 44.4°C / EDS 98.2% / 청정도 9 / 펠리클 71.0% / 재고 284매


실제 적용: `{'euv_throughput': 50, 'chiller_power': 85, 'auto_foup_order': False, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 없음


## Cycle 90 · mock · 2026-12-26T19:57:39+00:00

상태 WARNING / 챔버 56.8°C / EDS 93.87% / 청정도 15 / 펠리클 73.5% / 재고 114매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": true,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 50,
    "chiller_power": 85,
    "auto_foup_order": true,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": false
}
```


### ChatGPT 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 50,
    "chiller_power": 85,
    "auto_foup_order": true,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 50, 'chiller_power': 85, 'auto_foup_order': True, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 89 · hold · 2026-12-26T15:51:04+00:00

상태 NORMAL / 챔버 53.4°C / EDS 98.2% / 청정도 15 / 펠리클 77.0% / 재고 168매


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 없음


## Cycle 88 · hold · 2026-12-26T09:29:30+00:00

상태 NORMAL / 챔버 49.4°C / EDS 98.2% / 청정도 15 / 펠리클 80.5% / 재고 222매


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 없음


## Cycle 87 · mock · 2026-12-26T02:31:40+00:00

상태 NORMAL / 챔버 44.8°C / EDS 98.2% / 청정도 15 / 펠리클 84.0% / 재고 276매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### Gemini 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 86 · hold · 2026-12-25T22:04:32+00:00

상태 NORMAL / 챔버 39.4°C / EDS 98.2% / 청정도 16 / 펠리클 87.5% / 재고 130매


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': True, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 다음 사이클 재고 부족 예방 발주


## Cycle 85 · hold · 2026-12-25T17:09:16+00:00

상태 NORMAL / 챔버 33.2°C / EDS 98.2% / 청정도 17 / 펠리클 91.0% / 재고 184매


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 없음


## Cycle 84 · mock · 2026-12-25T09:57:04+00:00

상태 NORMAL / 챔버 26.0°C / EDS 94.56% / 청정도 21 / 펠리클 94.5% / 재고 238매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### ChatGPT 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 83 · hold · 2026-12-25T02:43:01+00:00

상태 NORMAL / 챔버 22.7°C / EDS 94.6% / 청정도 9 / 펠리클 97.5% / 재고 281매


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 없음


## Cycle 82 · hold · 2026-12-24T22:07:51+00:00

상태 NORMAL / 챔버 24.0°C / EDS 95.91% / 청정도 8 / 펠리클 100.0% / 재고 313매


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 없음


## Cycle 81 · mock · 2026-12-24T17:04:19+00:00

상태 WARNING / 챔버 34.8°C / EDS 95.91% / 청정도 12 / 펠리클 21.4% / 재고 113매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": true,
    "schedule_pm": true
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": true,
    "schedule_pm": true
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### Gemini 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": true,
    "schedule_pm": true
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': True, 'schedule_pm': True}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 펠리클 수명 한계: PM 예약


## Cycle 80 · mock · 2026-12-24T09:55:14+00:00

상태 WARNING / 챔버 27.8°C / EDS 96.19% / 청정도 7 / 펠리클 24.9% / 재고 167매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### ChatGPT 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 79 · mock · 2026-12-24T02:52:53+00:00

상태 WARNING / 챔버 37.5°C / EDS 93.33% / 청정도 11 / 펠리클 27.4% / 재고 197매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 50,
    "chiller_power": 85,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": false
}
```


### Gemini 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 50,
    "chiller_power": 85,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 50, 'chiller_power': 85, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 78 · mock · 2026-12-23T22:03:17+00:00

상태 WARNING / 챔버 31.0°C / EDS 96.66% / 청정도 6 / 펠리클 30.8% / 재고 251매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### ChatGPT 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 77 · mock · 2026-12-23T17:03:44+00:00

상태 WARNING / 챔버 41.2°C / EDS 91.47% / 청정도 7 / 펠리클 33.3% / 재고 281매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 50,
    "chiller_power": 85,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": false
}
```


### Gemini 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 50,
    "chiller_power": 85,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 50, 'chiller_power': 85, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 76 · hold · 2026-12-23T09:38:46+00:00

상태 NORMAL / 챔버 50.3°C / EDS 97.08% / 청정도 9 / 펠리클 36.0% / 재고 317매


실제 적용: `{'euv_throughput': 50, 'chiller_power': 85, 'auto_foup_order': False, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 없음


## Cycle 75 · mock · 2026-12-23T02:45:08+00:00

상태 WARNING / 챔버 63.7°C / EDS 95.28% / 청정도 14 / 펠리클 38.5% / 재고 147매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": true,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 50,
    "chiller_power": 85,
    "auto_foup_order": true,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": false
}
```


### Gemini 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 50,
    "chiller_power": 85,
    "auto_foup_order": true,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 50, 'chiller_power': 85, 'auto_foup_order': True, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 74 · hold · 2026-12-22T22:18:34+00:00

상태 NORMAL / 챔버 61.4°C / EDS 96.41% / 청정도 13 / 펠리클 42.5% / 재고 201매


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 없음


## Cycle 73 · hold · 2026-12-22T17:25:30+00:00

상태 NORMAL / 챔버 58.7°C / EDS 97.65% / 청정도 11 / 펠리클 46.2% / 재고 255매


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 없음


## Cycle 72 · mock · 2026-12-22T09:53:48+00:00

상태 NORMAL / 챔버 46.1°C / EDS 98.18% / 청정도 6 / 펠리클 49.7% / 재고 309매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### ChatGPT 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 71 · hold · 2026-12-22T02:49:26+00:00

상태 NORMAL / 챔버 42.1°C / EDS 98.2% / 청정도 7 / 펠리클 52.4% / 재고 145매


실제 적용: `{'euv_throughput': 50, 'chiller_power': 85, 'auto_foup_order': True, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 다음 사이클 재고 부족 예방 발주


## Cycle 70 · hold · 2026-12-21T21:14:35+00:00

상태 NORMAL / 챔버 51.4°C / EDS 98.2% / 청정도 9 / 펠리클 55.1% / 재고 181매


실제 적용: `{'euv_throughput': 50, 'chiller_power': 85, 'auto_foup_order': False, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 없음


## Cycle 69 · mock · 2026-12-21T12:12:35+00:00

상태 WARNING / 챔버 65.0°C / EDS 95.75% / 청정도 15 / 펠리클 57.6% / 재고 211매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 50,
    "chiller_power": 85,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": false
}
```


### Gemini 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 50,
    "chiller_power": 85,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 50, 'chiller_power': 85, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 68 · hold · 2026-12-21T04:23:22+00:00

상태 NORMAL / 챔버 51.6°C / EDS 98.2% / 청정도 15 / 펠리클 61.8% / 재고 265매


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 없음


## Cycle 67 · mock · 2026-12-20T23:48:19+00:00

상태 WARNING / 챔버 47.3°C / EDS 94.19% / 청정도 15 / 펠리클 65.3% / 재고 119매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": true,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": true,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### Gemini 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": true,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': True, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 66 · mock · 2026-12-20T20:30:20+00:00

상태 NORMAL / 챔버 42.3°C / EDS 98.2% / 청정도 15 / 펠리클 68.8% / 재고 173매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### ChatGPT 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 65 · hold · 2026-12-20T16:57:01+00:00

상태 NORMAL / 챔버 36.5°C / EDS 98.2% / 청정도 16 / 펠리클 72.3% / 재고 227매


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 없음


## Cycle 64 · hold · 2026-12-20T11:49:30+00:00

상태 NORMAL / 챔버 29.8°C / EDS 98.2% / 청정도 18 / 펠리클 75.8% / 재고 281매


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 없음


## Cycle 63 · mock · 2026-12-20T05:56:22+00:00

상태 NORMAL / 챔버 22.0°C / EDS 95.92% / 청정도 22 / 펠리클 79.3% / 재고 135매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": true,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": true,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### Gemini 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": true,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': True, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 62 · hold · 2026-12-20T00:31:48+00:00

상태 NORMAL / 챔버 22.0°C / EDS 98.2% / 청정도 7 / 펠리클 82.0% / 재고 171매


실제 적용: `{'euv_throughput': 50, 'chiller_power': 85, 'auto_foup_order': False, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 없음


## Cycle 61 · mock · 2026-12-19T21:35:52+00:00

상태 WARNING / 챔버 29.8°C / EDS 92.93% / 청정도 11 / 펠리클 84.5% / 재고 201매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 50,
    "chiller_power": 85,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": false
}
```


### Gemini 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 50,
    "chiller_power": 85,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 50, 'chiller_power': 85, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 60 · mock · 2026-12-19T18:09:03+00:00

상태 NORMAL / 챔버 22.0°C / EDS 98.2% / 청정도 4 / 펠리클 87.9% / 재고 255매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### ChatGPT 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 59 · hold · 2026-12-19T13:53:30+00:00

상태 NORMAL / 챔버 31.1°C / EDS 94.16% / 청정도 8 / 펠리클 87.9% / 재고 255매


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 없음


## Cycle 58 · mock · 2026-12-19T07:31:19+00:00

상태 NORMAL / 챔버 44.9°C / EDS 98.2% / 청정도 16 / 펠리클 89.4% / 재고 255매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### ChatGPT 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 57 · mock · 2026-12-19T01:30:42+00:00

상태 NORMAL / 챔버 36.8°C / EDS 98.2% / 청정도 14 / 펠리클 93.1% / 재고 309매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### Gemini 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 56 · hold · 2026-12-18T22:19:05+00:00

상태 NORMAL / 챔버 27.4°C / EDS 96.4% / 청정도 9 / 펠리클 96.8% / 재고 163매


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': True, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 다음 사이클 재고 부족 예방 발주


## Cycle 55 · hold · 2026-12-18T18:17:26+00:00

상태 NORMAL / 챔버 22.0°C / EDS 94.6% / 청정도 4 / 펠리클 100.0% / 재고 199매


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 없음


## Cycle 54 · mock · 2026-12-18T13:12:06+00:00

상태 NORMAL / 챔버 37.6°C / EDS 95.95% / 청정도 8 / 펠리클 100.0% / 재고 231매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### ChatGPT 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 53 · mock · 2026-12-18T06:20:26+00:00

상태 WARNING / 챔버 51.6°C / EDS 95.95% / 청정도 15 / 펠리클 21.9% / 재고 231매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": true
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": true
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### Gemini 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": true
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': True}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 펠리클 수명 한계: PM 예약


## Cycle 52 · mock · 2026-12-18T00:55:53+00:00

상태 WARNING / 챔버 47.3°C / EDS 96.23% / 청정도 15 / 펠리클 25.4% / 재고 285매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### ChatGPT 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 51 · mock · 2026-12-17T21:26:38+00:00

상태 WARNING / 챔버 42.3°C / EDS 96.5% / 청정도 14 / 펠리클 28.8% / 재고 139매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": true,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": true,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### Gemini 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": true,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': True, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 50 · mock · 2026-12-17T17:19:25+00:00

상태 WARNING / 챔버 36.5°C / EDS 96.78% / 청정도 13 / 펠리클 32.3% / 재고 193매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### ChatGPT 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 49 · hold · 2026-12-17T11:28:51+00:00

상태 NORMAL / 챔버 29.8°C / EDS 97.06% / 청정도 10 / 펠리클 35.8% / 재고 247매


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 없음


## Cycle 48 · mock · 2026-12-17T04:55:13+00:00

상태 NORMAL / 챔버 22.0°C / EDS 97.34% / 청정도 3 / 펠리클 39.2% / 재고 301매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### ChatGPT 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 47 · hold · 2026-12-16T23:32:14+00:00

상태 NORMAL / 챔버 44.1°C / EDS 97.34% / 청정도 6 / 펠리클 39.2% / 재고 301매


실제 적용: `{'euv_throughput': 0, 'chiller_power': 100, 'auto_foup_order': False, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 없음


## Cycle 46 · mock · 2026-12-16T17:28:59+00:00

상태 CRITICAL / 챔버 74.4°C / EDS 91.6% / 청정도 13 / 펠리클 39.2% / 재고 301매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 0,
    "chiller_power": 100,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": false
}
```


### ChatGPT 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 0,
    "chiller_power": 100,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": true
}
```


실제 적용: `{'euv_throughput': 0, 'chiller_power': 100, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 45 · mock · 2026-12-16T06:24:52+00:00

상태 NORMAL / 챔버 58.8°C / EDS 97.5% / 청정도 9 / 펠리클 44.8% / 재고 155매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": true,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": true,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### Gemini 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": true,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': True, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 44 · mock · 2026-12-15T12:56:47+00:00

상태 WARNING / 챔버 64.1°C / EDS 95.84% / 청정도 14 / 펠리클 47.2% / 재고 185매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 50,
    "chiller_power": 85,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": false
}
```


### ChatGPT 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 50,
    "chiller_power": 85,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 50, 'chiller_power': 85, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 43 · hold · 2026-12-14T16:09:00+00:00

상태 NORMAL / 챔버 61.9°C / EDS 96.84% / 청정도 13 / 펠리클 51.3% / 재고 239매


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 없음


## Cycle 42 · mock · 2026-12-14T01:15:30+00:00

상태 NORMAL / 챔버 48.9°C / EDS 98.2% / 청정도 9 / 펠리클 55.0% / 재고 293매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### ChatGPT 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 41 · mock · 2026-12-13T09:02:51+00:00

상태 WARNING / 챔버 62.0°C / EDS 96.8% / 청정도 15 / 펠리클 57.5% / 재고 123매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": true,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 50,
    "chiller_power": 85,
    "auto_foup_order": true,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": false
}
```


### Gemini 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 50,
    "chiller_power": 85,
    "auto_foup_order": true,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 50, 'chiller_power': 85, 'auto_foup_order': True, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 40 · hold · 2026-12-12T20:58:02+00:00

상태 NORMAL / 챔버 59.4°C / EDS 97.71% / 청정도 15 / 펠리클 61.3% / 재고 177매


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 없음


## Cycle 39 · mock · 2026-12-12T05:18:40+00:00

상태 NORMAL / 챔버 56.4°C / EDS 98.2% / 청정도 15 / 펠리클 64.8% / 재고 231매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### Gemini 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 38 · hold · 2026-12-11T11:42:00+00:00

상태 NORMAL / 챔버 52.9°C / EDS 98.2% / 청정도 14 / 펠리클 68.3% / 재고 285매


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 없음


## Cycle 37 · hold · 2026-12-10T22:04:39+00:00

상태 NORMAL / 챔버 48.9°C / EDS 98.2% / 청정도 13 / 펠리클 71.8% / 재고 139매


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': True, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 다음 사이클 재고 부족 예방 발주


## Cycle 36 · mock · 2026-12-10T05:53:41+00:00

상태 NORMAL / 챔버 32.3°C / EDS 98.2% / 청정도 10 / 펠리클 75.3% / 재고 193매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### ChatGPT 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 35 · hold · 2026-12-09T15:17:49+00:00

상태 NORMAL / 챔버 40.0°C / EDS 98.2% / 청정도 15 / 펠리클 78.0% / 재고 229매


실제 적용: `{'euv_throughput': 50, 'chiller_power': 85, 'auto_foup_order': False, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 없음


## Cycle 34 · mock · 2026-12-09T02:00:34+00:00

상태 WARNING / 챔버 51.7°C / EDS 94.86% / 청정도 31 / 펠리클 80.5% / 재고 259매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 50,
    "chiller_power": 85,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": false
}
```


### ChatGPT 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 50,
    "chiller_power": 85,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 50, 'chiller_power': 85, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 33 · mock · 2026-12-08T16:23:10+00:00

상태 WARNING / 챔버 47.5°C / EDS 98.2% / 청정도 15 / 펠리클 84.0% / 재고 113매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": true,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": true,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### Gemini 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": true,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': True, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 32 · hold · 2026-12-08T04:56:16+00:00

상태 NORMAL / 챔버 42.6°C / EDS 94.6% / 청정도 14 / 펠리클 87.5% / 재고 167매


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 없음


## Cycle 31 · hold · 2026-12-07T15:59:28+00:00

상태 NORMAL / 챔버 36.9°C / EDS 98.2% / 청정도 13 / 펠리클 91.0% / 재고 221매


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 없음


## Cycle 30 · mock · 2026-12-07T04:02:47+00:00

상태 NORMAL / 챔버 30.3°C / EDS 96.4% / 청정도 11 / 펠리클 94.5% / 재고 275매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### ChatGPT 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 29 · hold · 2026-12-06T22:39:53+00:00

상태 NORMAL / 챔버 27.7°C / EDS 94.6% / 청정도 9 / 펠리클 97.5% / 재고 318매


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 없음


## Cycle 28 · hold · 2026-12-06T15:54:11+00:00

상태 NORMAL / 챔버 29.8°C / EDS 95.75% / 청정도 8 / 펠리클 100.0% / 재고 350매


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 없음


## Cycle 27 · mock · 2026-12-06T06:12:22+00:00

상태 WARNING / 챔버 43.8°C / EDS 95.75% / 청정도 14 / 펠리클 19.4% / 재고 150매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": true,
    "schedule_pm": true
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": true,
    "schedule_pm": true
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### Gemini 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": true,
    "schedule_pm": true
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': True, 'schedule_pm': True}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 펠리클 수명 한계: PM 예약


## Cycle 26 · mock · 2026-12-05T23:52:56+00:00

상태 WARNING / 챔버 38.3°C / EDS 96.02% / 청정도 13 / 펠리클 22.8% / 재고 204매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### ChatGPT 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 25 · mock · 2026-12-05T17:48:29+00:00

상태 WARNING / 챔버 31.9°C / EDS 96.3% / 청정도 9 / 펠리클 26.2% / 재고 258매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### Gemini 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 24 · mock · 2026-12-05T08:50:10+00:00

상태 WARNING / 챔버 42.3°C / EDS 92.99% / 청정도 14 / 펠리클 28.6% / 재고 288매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 50,
    "chiller_power": 85,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": false
}
```


### ChatGPT 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 50,
    "chiller_power": 85,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 50, 'chiller_power': 85, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 23 · mock · 2026-12-05T00:42:56+00:00

상태 WARNING / 챔버 36.5°C / EDS 96.76% / 청정도 13 / 펠리클 32.0% / 재고 142매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": true,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": true,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### Gemini 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": true,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': True, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 22 · hold · 2026-12-04T17:45:19+00:00

상태 NORMAL / 챔버 29.8°C / EDS 97.04% / 청정도 10 / 펠리클 35.5% / 재고 196매


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 없음


## Cycle 21 · mock · 2026-12-04T08:53:09+00:00

상태 NORMAL / 챔버 22.0°C / EDS 97.32% / 청정도 2 / 펠리클 39.0% / 재고 250매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### Gemini 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 20 · hold · 2026-12-03T15:44:21+00:00

상태 NORMAL / 챔버 22.0°C / EDS 97.32% / 청정도 3 / 펠리클 39.0% / 재고 250매


실제 적용: `{'euv_throughput': 0, 'chiller_power': 100, 'auto_foup_order': False, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 없음


## Cycle 19 · hold · 2026-12-02T12:56:37+00:00

상태 NORMAL / 챔버 41.0°C / EDS 97.32% / 청정도 7 / 펠리클 39.0% / 재고 250매


실제 적용: `{'euv_throughput': 0, 'chiller_power': 100, 'auto_foup_order': False, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 없음


## Cycle 18 · mock · 2026-12-01T14:45:03+00:00

상태 CRITICAL / 챔버 70.8°C / EDS 92.84% / 청정도 15 / 펠리클 39.0% / 재고 250매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 0,
    "chiller_power": 100,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": false
}
```


### ChatGPT 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 0,
    "chiller_power": 100,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": true
}
```


실제 적용: `{'euv_throughput': 0, 'chiller_power': 100, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 17 · hold · 2026-11-30T23:34:04+00:00

상태 NORMAL / 챔버 60.0°C / EDS 97.03% / 청정도 15 / 펠리클 44.1% / 재고 304매


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 없음


## Cycle 16 · hold · 2026-11-30T10:20:28+00:00

상태 NORMAL / 챔버 57.1°C / EDS 98.01% / 청정도 15 / 펠리클 47.6% / 재고 158매


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': True, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 다음 사이클 재고 부족 예방 발주


## Cycle 15 · mock · 2026-11-30T01:09:41+00:00

상태 NORMAL / 챔버 53.7°C / EDS 98.2% / 청정도 15 / 펠리클 51.1% / 재고 212매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### Gemini 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 14 · hold · 2026-11-29T18:35:18+00:00

상태 NORMAL / 챔버 49.8°C / EDS 98.2% / 청정도 15 / 펠리클 54.6% / 재고 266매


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 없음


## Cycle 13 · hold · 2026-11-29T09:55:49+00:00

상태 NORMAL / 챔버 45.3°C / EDS 98.2% / 청정도 14 / 펠리클 58.1% / 재고 120매


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': True, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 다음 사이클 재고 부족 예방 발주


## Cycle 12 · mock · 2026-11-29T01:53:42+00:00

상태 NORMAL / 챔버 40.0°C / EDS 98.2% / 청정도 13 / 펠리클 61.6% / 재고 174매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### ChatGPT 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 11 · hold · 2026-11-28T20:46:33+00:00

상태 NORMAL / 챔버 48.9°C / EDS 94.61% / 청정도 23 / 펠리클 64.3% / 재고 210매


실제 적용: `{'euv_throughput': 50, 'chiller_power': 85, 'auto_foup_order': False, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 없음


## Cycle 10 · mock · 2026-11-28T12:45:25+00:00

상태 WARNING / 챔버 62.1°C / EDS 96.77% / 청정도 15 / 펠리클 66.8% / 재고 240매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 50,
    "chiller_power": 85,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": false
}
```


### ChatGPT 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 50,
    "chiller_power": 85,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 50, 'chiller_power': 85, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 9 · mock · 2026-11-28T03:45:34+00:00

상태 NORMAL / 챔버 59.6°C / EDS 97.64% / 청정도 15 / 펠리클 70.6% / 재고 294매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### Gemini 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 8 · hold · 2026-11-27T21:54:00+00:00

상태 NORMAL / 챔버 56.6°C / EDS 98.2% / 청정도 14 / 펠리클 74.1% / 재고 148매


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': True, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 다음 사이클 재고 부족 예방 발주


## Cycle 7 · hold · 2026-11-27T12:57:31+00:00

상태 NORMAL / 챔버 53.2°C / EDS 98.2% / 청정도 12 / 펠리클 77.6% / 재고 202매


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 없음


## Cycle 6 · mock · 2026-11-27T03:05:50+00:00

상태 NORMAL / 챔버 49.2°C / EDS 98.2% / 청정도 7 / 펠리클 81.1% / 재고 256매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### ChatGPT 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 5 · hold · 2026-11-26T20:00:14+00:00

상태 NORMAL / 챔버 50.8°C / EDS 98.2% / 청정도 9 / 펠리클 83.8% / 재고 292매


실제 적용: `{'euv_throughput': 50, 'chiller_power': 85, 'auto_foup_order': False, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 없음


## Cycle 4 · mock · 2026-11-26T10:32:28+00:00

상태 WARNING / 챔버 64.3°C / EDS 96.0% / 청정도 15 / 펠리클 86.2% / 재고 122매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": true,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 50,
    "chiller_power": 85,
    "auto_foup_order": true,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": false
}
```


### ChatGPT 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 50,
    "chiller_power": 85,
    "auto_foup_order": true,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 50, 'chiller_power': 85, 'auto_foup_order': True, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 3 · mock · 2026-11-26T01:39:43+00:00

상태 NORMAL / 챔버 49.2°C / EDS 94.34% / 청정도 14 / 펠리클 90.3% / 재고 176매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### Gemini 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음


## Cycle 2 · hold · 2026-11-25T17:30:53+00:00

상태 NORMAL / 챔버 44.6°C / EDS 98.2% / 청정도 13 / 펠리클 93.8% / 재고 230매


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: 정상 안정 구간: API 호출 없이 직전 제어 유지 및 SOP 점검

SOP 보정: 없음


## Cycle 1 · mock · 2026-11-25T06:09:27+00:00

상태 NORMAL / 챔버 43.4°C / EDS 98.2% / 청정도 12 / 펠리클 96.9% / 재고 275매


### ChatGPT (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 웨이퍼 후공정 최대48매/사이클·수율 94% 목표의 규칙 기반 제안",
  "create_issue_alert": false
}
```


### Gemini (모의)

```json
{
  "recommended_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "risk_analysis": "[MOCK] 챔버 온도·EDS 수율·청정도·수명·예상 잔고에 SOP 적용",
  "approves_proposal": true
}
```


### Gemini 의장 (모의)

```json
{
  "new_config": {
    "euv_throughput": 75,
    "chiller_power": 60,
    "auto_foup_order": false,
    "schedule_pm": false
  },
  "action_reason": "[MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)",
  "create_issue_alert": false
}
```


실제 적용: `{'euv_throughput': 75, 'chiller_power': 60, 'auto_foup_order': False, 'schedule_pm': False}`

사유: [MOCK] 규칙 기반 제어 확정 (실제 AI 호출 없음)

SOP 보정: 없음
