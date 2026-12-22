
# GitHub REST API – Developer Documentation

## 1. Project Overview

This project presents an independently developed technical documentation set for selected operations of the GitHub REST API.

The documentation is based on GitHub's publicly available REST API documentation, official OpenAPI specification, and practical API testing.

The objective is to explain how developers can retrieve repository information and manage repository issues using the GitHub REST API.

**Product:** GitHub REST API  
**API type:** REST  
**API base URL:** `https://api.github.com`  
**Documentation scope:** Repository and issue management  
**Source:** Official GitHub documentation

## 2. Project Objectives

This project demonstrates the ability to:

- Research and interpret official technical specifications.
- Explain REST API concepts and workflows.
- Document HTTP methods, endpoints, headers, and parameters.
- Describe request and response structures.
- Create accurate API request examples.
- Explain authentication, permissions, and error handling.
- Document pagination and rate-limiting behaviour.
- Work with OpenAPI specifications.
- Organize technical content for developer audiences.

## 3. Documentation Scope

The following API operations are included in this project.

| Operation | HTTP Method | Endpoint |
|---|---|---|
| Get a repository | GET | `/repos/{owner}/{repo}` |
| List repository issues | GET | `/repos/{owner}/{repo}/issues` |
| Create an issue | POST | `/repos/{owner}/{repo}/issues` |

## 4. Planned Documentation

The documentation set will include:

1. API Overview
2. Getting Started
3. Authentication and Permissions
4. API Request Structure
5. Repository API Reference
6. Issues API Reference
7. Request and Response Examples
8. HTTP Status Codes and Error Handling
9. Pagination
10. Rate Limits and Best Practices
11. OpenAPI Specification
12. API Testing and Validation

## 5. Tools and Technologies

- GitHub – Version control and documentation hosting
- Markdown – Structured technical authoring
- cURL – API request execution
- Postman – API exploration and testing
- OpenAPI – API specification
- Swagger Editor – Specification validation and visualization

## 6. Research Sources

All technical information will be verified against official sources.

- [GitHub REST API Documentation](https://docs.github.com/en/rest)
- [Getting Started with the REST API](https://docs.github.com/en/rest/using-the-rest-api/getting-started-with-the-rest-api)
- [Authentication](https://docs.github.com/en/rest/authentication/authenticating-to-the-rest-api)
- [Repository Endpoints](https://docs.github.com/en/rest/repos/repos)
- [Issue Endpoints](https://docs.github.com/en/rest/issues/issues)
- [Pagination](https://docs.github.com/en/rest/using-the-rest-api/using-pagination-in-the-rest-api)
- [Rate Limits](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api)
- [GitHub REST API OpenAPI Specification](https://github.com/github/rest-api-description)

## 7. Accuracy and Verification

The documentation will follow these principles:

- Use official documentation as the primary source of truth.
- Verify endpoint details against the published API specification.
- Test API requests wherever practical.
- Use actual API responses for response examples.
- Identify any illustrative or redacted values clearly.
- Record the API version used during testing.
- Avoid presenting assumptions as documented API behaviour.

## 8. Project Status

**Status:** In progress

This is an independent technical writing portfolio project. It is not official GitHub documentation and is not affiliated with GitHub.

