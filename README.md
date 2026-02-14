# Azure DevOps Certificate Handling Demo

Minimal Azure DevOps pipeline demonstrating secure certificate
retrieval from Azure Key Vault and runtime validation.

## Objective

Showcase secure handling of TLS certificates in CI pipelines.

## What This Demonstrates

- Azure DevOps YAML pipeline
- Azure Key Vault integration
- Secure secret retrieval
- Base64 decoding of PFX
- OpenSSL certificate validation
- Ephemeral file cleanup

## Flow

1. Pipeline triggers on main branch
2. Certificate is fetched from Azure Key Vault
3. PFX is decoded at runtime
4. Certificate metadata is validated using OpenSSL
5. Temporary file is removed

## Security Practices

- No hardcoded secrets
- Secrets managed in Key Vault
- No certificate stored in repository
- Ephemeral handling only

## Use Case

Enterprise CI environments requiring secure certificate usage
without exposing credentials in source control.
