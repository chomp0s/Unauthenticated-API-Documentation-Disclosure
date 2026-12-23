# 📄 Unauthenticated API Documentation Disclosure (Swagger UI / OpenAPI)

PoC for unauthenticated access to Swagger UI and the OpenAPI specification of the hidden B2B API in OWASP Juice Shop.

## 🎯 Vulnerability Details

* **Target Application:** OWASP Juice Shop
* **Vulnerable Endpoints:** `GET /api-docs/`, `GET /api-docs/swagger-ui-init.js`
* **Vulnerability Type:** Security Misconfiguration / Information Exposure
* **Severity:** 🟡 Medium
* **CWE:** CWE-200
* **OWASP Top 10:** A02:2025 – Security Misconfiguration

## 📝 Description

Swagger UI (`/api-docs/#/`) and the embedded OpenAPI 3.0 specification (`swaggerDoc` in `swagger-ui-init.js`) are accessible without authentication. The exposed spec describes the **NextGen B2B API 2.0.0** under `/b2b/v2`, including `POST /orders` and schemas `Order`, `OrderLine`, `OrderLinesData`, as well as `bearerAuth` (JWT).
