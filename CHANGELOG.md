# Changelog

## [Released] (v3.0.0)

### 🚀 New Features
- Added an optional `versionId` parameter to `GET /api-gateway/api/v1/did-doc`. Omit it to retrieve the latest DID Document.
- Added API key authentication for Ledger Service (LSS) requests. With the `lss` profile, the gateway sends `lss.api-key` in the `X-API-Key` header.

### 🔧 Changes
- Updated the server to 3.0.0 (`did-api-server-3.0.0.jar`).
- Replaced local utilities with `did-common-sdk-server` 3.0.0.
- Updated `did-crypto-sdk-server` to the same 3.0.0 JAR used by the other OpenDID servers.
- Updated the Docker image to Eclipse Temurin 21 (Jammy).
- Updated the release workflow to use the `V3.0.0` tag, list each commit on a separate line, and calculate SHA-256 from the JAR uploaded to the release.

## v2.0.0 (2025-05-30)

### 🚀 New Features
- Support for Besu blockchain

## [Unreleased] (v1.0.1)

### 🚀 New Features
- Added Spring Boot Actuator for the Orchestrator server

## v1.0.0 (2024-10-18)

### 🚀 New Features
- API Gateway Server
    - Get DID Document
    - Get VC Metadata
