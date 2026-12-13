# Changelog

## 1.7.0

- Adopt the shared Google signed Interactions replay and image metadata on Vertex AI.
  Compatibility: Requires swift-ai-google 1.8.0. Vertex 5.0.161 preserves embedding slice behavior. The direct test edits remove unused bindings or casts. GoogleVertexFileInspectionTests covers a signed MCP round trip through the shared converter.
