---
type: "ServiceGuide"
title: "Amazon API Gateway Cost Optimization Best Practices"
description: "Helps cut API Gateway costs by moving to HTTP APIs where possible, checking the response cache and throttling traffic."
status: "unverified"
tags: ["serverless", "prices-as-of-2026-04-03"]
sources:
  - resource: "urn:cost-coach:knowledge:serverless/api-gateway"
tree_path: "serverless/api-gateway"
aliases: ["Amazon API Gateway", "API Gateway"]
usage_types: ["ApiGatewayRequest", "ApiGatewayV2-Request"]
related_patterns: []
prices_as_of: "2026-04-03"
---
**Also known as:** Amazon API Gateway, API Gateway

**Cost Explorer usage types:** `ApiGatewayRequest`, `ApiGatewayV2-Request`

*Prices as of 2026-04-03; check the AWS pricing page.*

## Top Cost Drivers

1. **REST API vs HTTP API pricing** — REST APIs cost $3.50/million requests. HTTP APIs cost $1.00/million requests — 71% cheaper. Many teams use REST APIs for features they don't need (API keys, WAF, request/response transformation).
2. **Cache cost on REST APIs** — Response caching costs $0.02-$0.24/hour depending on cache size (0.5 GB to 237 GB). A 0.5 GB cache costs $14.40/month. If cache hit ratio is low (< 50%), the cache costs more than it saves.
3. **Data transfer** — API Gateway charges standard data transfer rates for responses. Large payloads (> 100 KB) served at high volume accumulate meaningful transfer costs.

## Quick Wins

1. **Switch REST APIs to HTTP APIs where possible** — HTTP APIs support Lambda, HTTP backends, JWT authorization, and CORS. If you don't need API keys, WAF integration, resource policies, request validation, or request/response transformation, HTTP API is functionally equivalent at $1.00/million vs $3.50/million. A service handling 10M requests/month saves ~$25/month.
2. **Audit REST API cache hit ratio** — Check `CacheHitCount` vs `CacheMissCount` in CloudWatch. If hit ratio is < 50% after a week, the cache is not paying for itself. Either improve cache key configuration or disable it.
3. **Use CloudFront in front of API Gateway** — CloudFront can cache API responses at edge locations, reducing API Gateway request counts. CloudFront + regional API Gateway endpoint is also cheaper than API Gateway's Edge-Optimized endpoint.

## REST vs HTTP API Decision

| Feature | REST API ($3.50/M) | HTTP API ($1.00/M) |
|---------|--------------------|--------------------|
| Lambda integration | Yes | Yes |
| HTTP proxy | Yes | Yes |
| JWT/Cognito auth | Yes (Cognito only) | Yes (any OIDC) |
| API keys / usage plans | Yes | No |
| WAF integration | Yes | No |
| Request validation | Yes | No |
| Request/response transform | Yes | No |
| WebSocket | No (separate) | No (separate) |
| Private integrations (VPC Link) | Yes | Yes |

## Optimization Strategies

1. **Use Lambda function URLs for internal/service-to-service calls** — Lambda function URLs are free (you only pay for Lambda invocations). If your API Gateway is just a pass-through to Lambda with no auth, throttling, or transformation, function URLs eliminate API Gateway costs entirely.

2. **Set appropriate throttling limits** — Default account-level throttling is 10,000 requests/second. Set per-stage and per-method throttle limits to prevent unexpected traffic spikes from inflating costs. This is especially important for public-facing APIs.

3. **Use request validation on REST APIs to reject bad requests early** — Invalid requests that pass through to Lambda still incur both API Gateway and Lambda charges. REST API request validation rejects malformed requests at the gateway level, saving Lambda invocation costs.

## Monitoring Checklist

- Track `Count` metric per API/stage/method to identify the highest-volume endpoints.
- Monitor `5XXError` and `4XXError` rates — errors still cost the same per request.
- Review Cost Explorer for `ApiGatewayRequest` vs `ApiGatewayV2-Request` usage types to see which APIs are REST vs HTTP.

## See also

- [AWS Lambda Cost Optimization Best Practices](../compute/aws-compute-lambda.md) (AWS Lambda)
- [Amazon CloudFront Cost Optimization Best Practices](../networking/aws-networking-cloudfront.md) (Amazon CloudFront)
