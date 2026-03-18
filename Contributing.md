# Contributing

Contributions are welcome. The most impactful contributions are new knowledge modules — they directly improve Forge's ability to help developers.

---

## Adding a Knowledge Module

### 1. File naming convention
```
UE5_[Domain]_Guide_v1.0.md        (for how-to / setup content)
UE5_[Domain]_Knowledge_v1.0.md    (for reference / pattern content)
```

### 2. Required structure

Every knowledge file must follow this structure:

```markdown
# UE5 [Domain] — Knowledge Guide v1.0

---

## 1. OVERVIEW
Brief explanation of the domain and why it matters.

---

## 2. SETUP / CORE CONCEPTS
C++ setup with complete, compilable code examples.

---

## 3. COMMON PATTERNS
The 3-5 most important patterns developers use in this domain.

---

## 4. COMMON ERRORS AND FIXES

### ERROR-XX01: [Error name]
**Cause:** Why this happens.
**Fix:**
[Code example]

### ERROR-XX02: ...

---

## 5. AGENT RULES
Bullet points that tell Forge exactly how to respond to questions in this domain.
These are critical — they guide the AI's diagnostic logic.

Example:
- Null pointer on BeginPlay → check UPROPERTY() (ERROR-XX01)
- Works in editor, fails packaged → check cook path (ERROR-XX02)
```

### 3. Add to KNOWLEDGE_MAP in server.py

Open `server.py` and add your keywords to `KNOWLEDGE_MAP`:
```python
"your_topic":    "UE5_YourDomain_Guide_v1.0.md",
"your_keyword2": "UE5_YourDomain_Guide_v1.0.md",
```

### 4. Submit a Pull Request

Include in your PR description:
- What domain the module covers
- What questions it answers that weren't previously covered
- Any sources used (Epic documentation, known community patterns, etc.)

---

## Improving Existing Modules

If you find an error, missing pattern, or outdated information:

1. Edit the relevant `.md` file in `knowledge/`
2. Submit a PR with a brief description of what changed and why

For version-specific changes (e.g., a fix that only applies to UE5.4+), note the version in the fix:
```markdown
**Fix (UE5.4+):**
```

---

## Reporting Issues

Open an issue on GitHub for:
- Incorrect diagnosis (Forge gave wrong advice)
- Missing knowledge (Forge couldn't answer a common question)
- MCP server bugs
- Documentation errors

**For incorrect diagnosis**, include:
- The question you asked
- What Forge said
- What the correct answer is
- Your UE version

---

## Code Contributions

For `server.py` changes:

1. Keep the existing tool interface stable — don't rename or remove tools
2. New tools should follow the existing pattern: Tool definition in `list_tools()`, handler in `call_tool()`
3. All file I/O must use the `read_tail()` helper for log reading (memory-safe)
4. Test with `python3 -c "import ast; ast.parse(open('server.py').read())"` before submitting

---

## Knowledge Quality Standards

Forge's value comes from the accuracy of its knowledge base. Low-quality submissions reduce trust in the tool.

**Good knowledge file:**
- All code examples compile (verified against a real UE5 project or official docs)
- Error patterns are real — taken from actual UE5 error messages, not guessed
- Agent Rules section is specific — "if X then Y" not "consider checking for issues"
- Version-specific information is labeled

**Not acceptable:**
- Code that doesn't compile
- Patterns copied from tutorials without verification
- Generic advice that doesn't reference UE5-specific behavior

---

## License

By contributing, you agree that your contribution will be licensed under the MIT License.