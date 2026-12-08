# BookBazaar - Demo Guide

> **Status: placeholder.** This document will be completed in Phase 10 (validation) once the checkout flow and payment-failure scenarios are implemented and actually tested. It will provide reproducible, step-by-step instructions (with real request/response examples) to demonstrate:
>
> - The full customer journey (register -> browse -> cart -> checkout -> order tracking -> review).
> - Each of the 5 payment scenarios (success, temporary failure+retry, service unavailable, permanent failure, unknown outcome) with expected log output and resulting order status.
> - Circuit breaker state transitions.
> - Dead-letter topic inspection after exhausted Kafka consumer retries.
