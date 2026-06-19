# Cloud System Validation — Verizon Cloud Platform Simulation

**Tools:** Python, Command-Line Testing | **Completed:** February 2026

## Overview

As part of Verizon's Cloud Platform Job Simulation (Forage), I designed and tested a hypothetical VPN product for Verizon's Cloud Computing team, validating it against core cloud-native architecture principles.

## What Was Tested

| Trait | What It Means | How It Was Validated |
|---|---|---|
| **Redundancy** | System continues operating if a component fails | Scripted simulated component failure, verified failover behavior |
| **Resiliency** | System recovers gracefully from disruption | Tested recovery time and state consistency after simulated outage |
| **Least-Privilege** | Components only have the access they need | Reviewed permission scopes per service, flagged over-privileged components |

## Approach

```python
# Simplified example of the validation approach
def test_redundancy(component):
    simulate_failure(component)
    assert system.is_operational(), f"{component} failure broke the system"

def test_least_privilege(service):
    permissions = get_permissions(service)
    assert permissions == service.required_permissions, "Over-privileged service detected"
```

Command-line Python scripts were used to systematically run these checks rather than relying on manual inspection — the same approach used in automated integration testing.

## Findings & Communication

Beyond the scripted tests, I researched broader application security approaches and consolidated findings into a technical presentation aimed at the engineering team — translating raw test results into actionable architectural recommendations.

## Relevance to Systems Engineering

This project mirrors integration and verification work in systems engineering: define the requirements a system must meet (redundancy, resiliency, least-privilege), build repeatable tests against those requirements, and document findings for engineering stakeholders.
