# ARCHITECTURE_NOTES.md

## Nervous System Mapping

Roo Code’s extension host operates through a tool loop, where agent actions are mediated by specialized tool handlers. The most critical tools for agentic workflows are:

- **ExecuteCommandTool**: Handles CLI command execution. Entry point: `src/core/tools/ExecuteCommandTool.ts` (class `ExecuteCommandTool`, function `executeCommandInTerminal`).
- **WriteToFileTool**: Handles file writing operations. Entry point: `src/core/tools/WriteToFileTool.ts` (class `WriteToFileTool`).

## Tool Loop Trace

- **execute_command**: Managed by `ExecuteCommandTool`. The `execute()` method validates, approves, and dispatches commands. Actual execution is performed by `executeCommandInTerminal`, which manages terminal output, error handling, and UI updates.
- **write_to_file**: Managed by `WriteToFileTool`. The `execute()` method validates path/content, handles access control, manages diffs, and writes files. Approval and diff visualization are integrated before final write.

## Prompt Builder Location

- **System Prompt Construction**: The system prompt is built in `src/core/prompts/system.ts` (function `SYSTEM_PROMPT`). This function aggregates architectural rules, mode instructions, tool guidelines, and context. It is invoked via `generateSystemPrompt` in `src/core/webview/generateSystemPrompt.ts`.

## Summary

- The nervous system is composed of tool handlers and prompt builders.
- All agent actions are routed through these handlers, enabling traceability and governance.
- The architecture supports intent-code traceability by linking business intent, tool execution, and prompt instructions.

---

This mapping provides a foundation for instrumenting deterministic hooks, enforcing context, and tracing intent in subsequent phases.
