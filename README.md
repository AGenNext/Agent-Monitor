# Agent-Monitor

Agent-Monitor owns live monitoring, detection, and signal generation for AGenNext agents, runtimes, deployments, workflows, tools, payments, and governed operations.

## Decision

Agent-Monitor detects what is happening now.

It emits live operational, security, drift, health, billing, and failure signals that downstream systems can analyze, interpret, or enforce.

```txt
Agent-Monitor
  = live detection and monitoring signals

Agent-Analytics
  = metrics, aggregation, quantitative trends

Agent-Insights
  = actionables, journals, whitepapers, strategic recommendations

AAGFE
  = continuous governance enforcement and kill-switch state

Agent-Platform
  = final operational authority
```

## Scope

Agent-Monitor owns:

- live runtime monitoring
- deployment monitoring
- workflow monitoring
- tool failure monitoring
- agent failure monitoring
- drift detection signals
- security gap signals
- billing gap signals
- health degradation signals
- anomaly detection signals
- incident signal generation
- monitor event schemas
- alert routing metadata

Agent-Monitor does not own:

- metric aggregation over time
- dashboard analytics
- published insights or whitepapers
- final platform decisions
- kill-switch authority
- deployment execution
- runtime execution

## Boundary

| Component | Responsibility |
|---|---|
| Agent-Monitor | Live monitoring and signal generation |
| Agent-Analytics | Metrics, aggregation, trends, quantitative analysis |
| Agent-Insights | Actionable interpretation and publications |
| Agent-Health | Health check definitions and health results |
| Agent-Guard | External attack/input protection signals |
| Agent-Security | Vulnerability and hardening findings |
| Agent-Traces | Timeline evidence and trace records |
| AAGFE | Continuous governance and kill-switch enforcement |
| Agent-Platform | Final operational decisions |

## Signal types

```txt
runtime_error
agent_failure
tool_failure
deployment_failure
security_gap
drift_detected
health_degraded
billing_gap
cost_anomaly
policy_violation
handoff_failure
payment_reconciliation_gap
external_attack_signal
cognitive_risk_signal
```

## Monitoring flow

```txt
runtime/deployment/agent/tool emits event
  ↓
Agent-Monitor detects live signal
  ↓
Agent-Traces records evidence
  ↓
Agent-Analytics aggregates metrics over time
  ↓
Agent-Insights produces actionable interpretation when needed
  ↓
AAGFE may restrict, pause, quarantine, rollback, or stop
  ↓
Agent-Platform decides final operational response
```

## Monitor event shape

```txt
monitor_event_id
source
space_id
run_id
agent_id
signal_type
severity
summary
evidence_refs
trace_refs
recommended_route
created_at
```

## Rule

Monitoring is signal generation, not final authority.

Agent-Monitor detects and reports; AAGFE enforces continuous governance state; Agent-Platform decides operational actions.
