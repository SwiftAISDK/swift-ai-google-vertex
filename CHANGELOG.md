# Changelog

## 1.5.0

- Forward per-file options on Vertex Gemini inputs and eligible Cloud Storage tool results using the Vertex and Google namespaces. Send Interactions function results at the top level and keep each file selection attached to its call ID and signature. Retain existing routing and authentication behavior across Gemini, Vertex-hosted Anthropic, xAI, and MaaS. Reviewed npm @ai-sdk/google-vertex 5.0.144 to 5.0.149. Offline validation passed with 56 owning packages, 3839 reported owning tests, 1761 compatibility tests and 55 tooling tests. The source audit records matching-release changes and retained coverage gaps. Paid provider calls were skipped.
  Compatibility: Add shared file inspection capabilities for Vertex GenerateContent and Interactions on supported models. SwiftAIGoogle 1.6.0 is required for the shared provider options, function-response file support helper and Interactions supported URL SPI.
